# Suricata IDS — Deployment and the "Running but Blind" Troubleshooting Case

Phase 2's final component was a Suricata intrusion detection system on the same host, completed December 13, 2026. Suricata **7.0.3** (distro packages) runs in **IDS (detect-only) mode by design** — it alerts; it does not block. Rules are the Emerging Threats Open set, refreshed with `suricata-update`: 69,655 rules in the downloaded set, 53,677 enabled, and **53,678 loaded** by the engine — the +1 is a local rule described below.

The deployment worked in the end, and the detection is verified. But the honest center of this document is the troubleshooting case in the middle: for a stretch of the build, the sensor was *running* and *completely blind*, and every surface-level check said it was fine.

## The Test Rule

The standard quick check for a NIDS is the test page at testmynids.org, whose content deliberately matches a well-known signature. It turned out the domain is now **parked and for sale** — the test content no longer exists, so it can no longer prove anything. Instead, a custom local rule was written in `/etc/suricata/rules/local.rules`:

- **Alert on ICMP echo** (ping), **SID 1000001**, classification *misc-activity*

A ping is trivial to generate on demand, in both directions, from the host itself — a self-contained detection test that depends on nothing external.

## Troubleshooting Narrative

### Problem 1: the local rule never reached the engine

**Symptom.** After writing the rule and running `suricata-update`, no alert fired on ping.

**Evidence.** Grepping the merged output file (`/var/lib/suricata/rules/suricata.rules`) for the rule's message text returned **nothing** — the rule was not in the file the engine loads. `suricata-update` had not merged `local.rules` from `/etc/suricata/rules/`.

**Fix.** List `local.rules` as a **second rule-file** in `suricata.yaml` alongside the merged file, then restart. The engine's load report then read *"2 rule files processed, 53,678 rules successfully loaded, 0 rules failed"* — the count itself (53,677 + 1) confirming the local rule was finally in.

### Problem 2: loaded rules, still zero alerts — the sensor was blind

**Symptom.** With the rule confirmed loaded, repeated pings produced **zero alerts** in both `fast.log` and `eve.json`.

**Evidence — the decisive clue.** It was not just alerts that were missing. `eve.json`, `fast.log`, and `stats.log` were **all 0 bytes**, while `suricata.log` was actively growing — and the control socket (`suricatasc`) **refused connections**. A sensor that has written no events, no stats, and no alerts of any kind since startup is not "seeing clean traffic"; it is not seeing traffic at all. Meanwhile `systemctl status` reported the service as **`active (running)`** the entire time.

**Root cause.** Process inspection showed the daemon's command line: `suricata -D --af-packet -c /etc/suricata/suricata.yaml` — **no `-i` flag**. Without one, Suricata uses the interface named in the config's `af-packet` section, which still held the package default: **`eth0`**. This host is Wi-Fi-only — **`eth0` does not exist on it**. The log confirmed the consequence verbatim: the capture worker was thread **`W#01-eth0`**, reporting *"failed to find interface: No such device"* and *"failed to init socket for interface"* — the capture thread had failed to start on every single run, while the rest of the daemon (rule loading, logging, systemd's view of the process) carried on normally.

Two red herrings are worth recording:

- The interface had first been set in `/etc/default/suricata` (`IFACE=`), the traditional location — but the **native systemd unit ignores that file**, so the edit changed nothing.
- The earlier `suricata -T` config tests had all *passed* — because they were run with `-i <WIFI_INTERFACE>` passed explicitly, which masked the fact that the service itself never supplied it. A test that overrides the faulty value cannot detect the fault.

**Fix.** Set `interface: <WIFI_INTERFACE>` in `suricata.yaml` (three interface entries: AF_PACKET, and the other capture sections that reference the default).

**Verification.** On restart, the startup log was different in kind, not just in content:

- The engine **bound to the real interface** (its MTU was logged)
- **8 worker threads** were created and the log announced **"Engine started"**
- All three outputs — `eve.json`, `fast.log`, `stats.log` — initialized and began **growing**
- A test ping then fired the custom rule in `fast.log` **in both directions** — request (`<DNS_SERVER_IP>` → the external test address) and reply — with the expected classification (*Misc activity*) and priority (3)
- The alert count in `eve.json` reached **10** (the pings from this test and the earlier verification rounds, now actually being seen)

## Honest Scope — What This Sensor Can and Cannot See

This needs to be stated as plainly in the portfolio as it was in planning:

- The sensor inspects traffic **on the host's own interface**. That includes the host's DNS/DHCP service traffic and the **outside leg of the WireGuard tunnel** (the encrypted UDP flows to and from VPN clients).
- It does **not** see other LAN devices' traffic. On a switched/wireless network, one host's interface only receives its own traffic plus broadcast/multicast — there is no managed switch with a **mirror/SPAN port** feeding this sensor, and until there is, no rule set changes that fact.
- Encrypted content stays encrypted: Suricata sees the WireGuard flows' metadata, not the plaintext inside the tunnel.
- Detect-only means detect-only: an alert is a log entry for a human to review. Nothing is blocked, dropped, or automatically answered.

Within that scope the deployment is real and proven: a current ET Open ruleset, a working capture path, structured `eve.json` output of the kind a SIEM would ingest, and a demonstrated detection generated on demand.

## Lessons Carried Forward

1. **"Service running" ≠ "sensor capturing."** systemd reports the process; only the outputs report the work. Zero-byte log files on a supposedly live sensor are a symptom, not a quiet day.
2. **Verify a sensor with a detection you generate yourself.** If you cannot make it alert on demand, you have no evidence it will alert when it matters.
3. **Check the running process's actual command line** (`ps`) when behavior contradicts configuration — the gap between the config you edited and the arguments the daemon actually received is where this class of fault lives.
4. **A test that overrides the suspect value masks the fault.** The `-T` tests were correct *and* misleading, for the same reason.

# Troubleshooting Log — AdGuard Home Build

These are the real diagnostic notes from the December 13, 2026 build, in the order the problems occurred. They are kept because the troubleshooting method is the portfolio evidence: each entry names the symptom, the check that isolated the cause, and the fix.

---

## Entry 1 — Dashboard unreachable while the service reports healthy

**Symptom:** After installation and a static-IP change, the AdGuard web interface would not load — neither at the server's LAN address nor at `127.0.0.1`.

**Checks:**

```bash
sudo systemctl status AdGuardHome --no-pager
```

Result: `loaded`, `enabled`, **`active (running)`**, with a main PID. The service was genuinely up.

```bash
sudo ss -tlnp | grep AdGuardHome
```

Result: `LISTEN 0 4096 *:3000 *:* users:(("AdGuardHome",pid=<PID>,fd=10))` — the process was listening, but on **port 3000**, not port 80.

```bash
curl -I http://127.0.0.1:3000
```

Result: `HTTP/1.1 302 Found` with `Location: /install.html` — the setup wizard, answering correctly.

**Root cause:** The initial setup wizard had never been completed. Until it is, AdGuard Home serves only the installer, on port 3000; the port-80 dashboard does not exist yet. A browser HTTPS auto-upgrade made the failure look like a dead server instead of a wrong-port/wrong-scheme problem.

**Fix:** Open `http://127.0.0.1:3000/install.html` (explicitly `http://`) and complete the wizard.

**Lesson:** *Service running ≠ application reachable.* "Active (running)" proves the process exists; `ss` proves what it is listening on; `curl` proves what it answers. Check all three before concluding anything is broken.

---

## Entry 2 — The mistyped command (a small entry, kept on purpose)

**Symptom:** A diagnostic command returned pages of `sudo` usage text instead of socket information.

**Cause:** The command was typed as `sudo -tlnp | grep AdGuard` — the `ss` was dropped. `sudo` received flags meant for `ss` and printed its own usage.

**Lesson:** Read error output for what it actually is. Usage text from the wrong program is a typing error, not a system fault — and noticing that in the screenshot immediately saved a pointless detour into permissions and PATH theories.

---

## Entry 3 — Wizard warning: "This port is already in use" (port 53)

**Symptom:** At the wizard's DNS step, port 53 was flagged as already in use, with a note that it is often occupied by the systemd-resolved stub listener.

**Check:**

```bash
sudo ss -tulnp | grep ':53'
```

Result: `systemd-resolve` holding UDP and TCP on **`127.0.0.53:53`** and **`127.0.0.54:53`**. The same output showed `avahi-daemon` on **5353** — mDNS. Port 5353 is not port 53; avahi was a non-issue and was left alone.

**Fix applied:** Bind AdGuard's DNS to the specific LAN interface instead of all interfaces. The stub listener's addresses are not on that interface, so the conflict disappears, and the LAN address is the only one clients use. (The `DNSStubListener=no` alternative is documented in the [build guide](build-guide.md); the drop-in had actually been created and `systemd-resolved` restarted during this build, and the stub was still holding the port per `ss` — which is exactly why the fix was verified against `ss` output rather than assumed.)

**Lesson:** Identify the holder before changing anything — and after changing anything, re-check. A warning that names a *likely* culprit is a hypothesis, not a diagnosis.

---

## Entry 4 — "We could not confirm that this network interface has a static IP"

**Symptom:** AdGuard's DHCP page warned that a DHCP server requires a static IP and that it could not confirm the interface had one — even though a static address had just been assigned.

**Check:** The assignment was verified in the operating system itself (Network settings for the connection: IPv4 method **Manual**, with the intended address, netmask, and gateway), and the address was confirmed live with `hostname -I`.

**Assessment:** The warning reflects a limitation of the application's ability to inspect a NetworkManager-managed configuration, not an actual missing static assignment. The prerequisite was genuinely met, verified at the layer that owns it.

**Lesson:** A tool's warning is a prompt to verify, not a verdict in either direction. Verify at the authoritative layer — here, the OS network configuration — and then proceed (or stop) based on that evidence.

---

## Entry 5 — dhcpv6 bind warning during DHCP staging

**Symptom:** While staging AdGuard's DHCP server, an error appeared: `dhcpv6: Couldn't listen on :546 ... bind: address already in use` (DHCPv6 server port 546 already held on the interface, by the host's own DHCPv6 client).

**Assessment:** Non-blocking, by scope. This design deploys **IPv4** DHCP; DHCPv6 service was never part of it. The IPv4 DHCP configuration saved and later enabled normally. The warning was recorded rather than chased.

**Lesson:** Not every error in a log is on the critical path. Classify findings as blocking or non-blocking against the actual design before spending effort — and write down the reasoning, because "ignored a warning" and "assessed a warning as out of scope" are very different things in a review.

---

## Summary of Diagnostic Habits Used

1. Prove process state (`systemctl status`), listening state (`ss`), and application behavior (`curl`) separately.
2. Identify the owning process before changing configuration.
3. Distinguish look-alike output (port 53 vs. 5353; one program's usage text vs. another's errors).
4. Verify prerequisites at the layer that owns them, not only where the warning appears.
5. Classify every warning as blocking or non-blocking against the design, and record the call.

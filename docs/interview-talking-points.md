# Interview Talking Points — AdGuard Home DNS/DHCP Build

Short, honest explanations of this project for interviews. Every point below is drawn from the build as documented in this repository.

---

**"Tell me about a technical project you've completed."**

> I deployed network-wide DNS filtering on my home network using AdGuard Home on a Linux Mint host. The interesting part is that my ISP gateway wouldn't let me set a custom DNS server in its DHCP options, so I redesigned around it: I disabled the gateway's DHCP and enabled AdGuard's built-in DHCP server, so every device that joins or renews a lease automatically gets AdGuard as its DNS. It's live and serving the whole network, and I documented the build, the troubleshooting, and the limitations in a portfolio repository. The same day I hardened that host — firewall, key-only SSH, automated backups — and added a WireGuard VPN and a Suricata IDS on it, each verified the same way.

**The design decision: DHCP takeover, and why**

> The goal was filtered DNS for every device with no per-device configuration. The gateway couldn't hand out a custom DNS address, and manual per-device DNS leaves gaps — new devices just bypass it. Moving DHCP itself to AdGuard was the only option that covered everything by default. I staged AdGuard's DHCP with a scope that excluded the server's own static address, disabled the gateway's DHCP, and enabled AdGuard's immediately after, so the network was never without a DHCP server for more than moments.

**Diagnosing the port conflict: identify the holder first**

> During setup, the wizard said port 53 was already in use. Instead of guessing, I ran `ss` to see exactly which process held it: systemd-resolved's stub listener on 127.0.0.53 and 127.0.0.54. The same output showed avahi on port 5353 — which looks similar but is a different port and a different service, so I left it alone. The fix was to bind AdGuard's DNS to the specific LAN interface, since the stub addresses aren't on that interface. The habit I took from it: identify the owner before you change anything, and re-check after.

**"Service running" is not "application working"**

> At one point the AdGuard service showed `active (running)` in systemd, but the dashboard wouldn't load anywhere. Checking listening sockets showed the process was only on port 3000, and a `curl` request got a redirect to `/install.html` — the setup wizard had never been finished, so the real dashboard didn't exist yet. I now check three separate things when a service "isn't working": is the process running, what is it listening on, and what does it actually answer.

**The Suricata story: "service running" is not "sensor capturing"**

> When I deployed Suricata on the same host, systemd said `active (running)` and the rules loaded cleanly — 53,678 of them — but the sensor produced zero alerts. The tell was that *all* of its output files — eve.json, fast.log, stats.log — were 0 bytes while its main log kept growing. A sensor that has written nothing at all isn't seeing clean traffic; it's seeing nothing. Checking the running process's command line showed it had been started with `--af-packet` and no interface flag, so it used the config's default interface — `eth0`, which doesn't exist on that Wi-Fi-only laptop. Its capture thread had failed on every start while everything else looked healthy. My config tests had even passed, because I'd run them with the correct interface passed explicitly — the test was overriding the exact value that was broken. The fix was one line in the config, and I verified it the only way that counts: I generated traffic my own custom rule should catch — a ping, SID 1000001 — and watched it fire in both directions. My rule now is: never trust a sensor you haven't personally made alert.

**The WireGuard design: full tunnel, DNS through AdGuard**

> I built the VPN on the same host deliberately. The phone's tunnel is full-tunnel — all traffic rides home — and its DNS is set to the AdGuard server, so the filtering and query visibility I built in Phase 1 apply on any network, not just at home. The tunnel uses its own subnet, NATed out the host because the ISP gateway can't be given a route to it — the same "redesign around the gateway" pattern as the DHCP takeover. Private keys were never displayed anywhere in the process: they were generated straight into root-only files, substituted into configs from those files, and the phone got its config by scanning a QR code off the terminal. And I verified it in two stages — handshake on the LAN first, then the real test: phone on cellular with Wi-Fi off, handshake coming in through the public IP with megabytes of real traffic moving.

**The firewall exception that isn't a mistake**

> My UFW policy is default-deny with everything restricted to the LAN — except port 67, DHCP, which is open. That looks like a hole until you think about how DHCP works: requests come from devices that don't have an IP address yet, broadcasting from 0.0.0.0. A source-restricted rule can never match them, so restricting port 67 to the LAN subnet would break the service the rule is supposed to protect. Knowing *why* an exception exists — and being able to explain it — is the difference between a policy and a pile of rules.

**Verification discipline: prove it from the client's side**

> I didn't call the build done when the settings saved. The first client that reconnected pulled an address from AdGuard's own DHCP scope — an address only AdGuard could have issued — and the dashboard showed 100% of that client's queries flowing through it, with real telemetry domains from its software already being blocked. Leases and query logs are evidence; a toggle in a UI is just a claim.

**Knowing and stating the limitations**

> The design has a single point of failure — if that host goes down, DHCP and DNS go with it — and the gateway still advertises IPv6, so some devices can leak queries over IPv6 DNS. I documented both, with mitigation options, in the same repository as the build. I'd rather explain a limitation and its fix path in an interview than have it discovered later. In an enterprise environment I'd also flag that a setup like this needs redundancy before it could be considered production-grade.

**How this connects to help desk / IAM work**

> The transferable skills are the fundamentals and the method: DNS and DHCP are behind a huge share of "the internet is down" tickets and behind how users reach the identity providers they sign in to; Linux service management and log review are daily support skills; and the diagnose-then-verify loop — identify the process, check the logs, prove the fix from the user's side — is exactly the workflow I'd use on a service desk.

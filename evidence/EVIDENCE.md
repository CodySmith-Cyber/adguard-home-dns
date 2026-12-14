# Evidence — Home Network Defense Box

Screenshots from the live build on the Linux Mint defense box, December 13, 2026. All addresses shown are private RFC1918 LAN addresses. No public IP addresses, DDNS hostnames, tokens, or key material appear in any image (the WireGuard private key is shown as "(hidden)" by `wg show` itself).

## 01 — AdGuard Home dashboard
![AdGuard Home dashboard](01-adguard-dashboard.png)
**What it shows:** AdGuard Home running with protection on — 59 DNS queries processed, 6 ads blocked (10%), top client codys-pc at 10.0.0.104.
**What it proves:** AdGuard Home is live as the network's DNS server and actively filtering; a LAN client is leasing an address in the AdGuard DHCP range and resolving through it.

## 02 — Suricata running with the full rule set loaded
![Suricata status](02-suricata-rules-loaded.png)
**What it shows:** `suricata.service` active (running) on interface wlp0s20f3, with the startup log confirming "53678 rules successfully loaded" and "53683 signatures processed."
**What it proves:** Suricata 7.0.3 is running in detect-only IDS mode with the Emerging Threats Open rule set plus the local test rule — and capturing on the correct Wi-Fi interface (the fix for the silent eth0 capture failure).

## 03 — Suricata detection test
![Suricata detection test](03-suricata-detection-test.png)
**What it shows:** A ping test to 1.1.1.1 and the resulting alerts in `/var/log/suricata/fast.log` — "[1:1000001:1] LOCAL TEST – ICMP echo detected" in both directions — with an eve.json alert count of 10.
**What it proves:** End-to-end detection works: the custom local rule (SID 1000001) fires on real traffic and alerts land in both fast.log and eve.json.

## 04 — WireGuard tunnel status
![WireGuard status](04-wireguard-status.png)
**What it shows:** `wg show` output for interface wg0 — listening port 51820, peer with allowed IP 10.8.0.2/32, a handshake 16 seconds old, and transfer counters.
**What it proves:** The WireGuard server is up and a phone client has an established tunnel into the home network.

## 05 — Key-only SSH verified
![SSH key-only auth](05-ssh-key-only-auth.png)
**What it shows:** Repeated "Permission denied (publickey)" responses when connecting to mint@10.0.0.95 without the key.
**What it proves:** Password authentication is disabled — SSH access to the box is key-only, verified from the connecting machine (not just configured).

## 06 — Configuration backup created and copied off-box
![Config backup](06-config-backup.png)
**What it shows:** Creation of `adguard-box-2026-12-13.tar.gz` containing AdGuardHome.yaml and its data directory, the SSH key-only drop-in, UFW rules, and the unattended-upgrades config — followed by an `scp` copy of the archive to the Windows PC at 100%.
**What it proves:** The backup works and an off-box copy exists, so the box can be rebuilt from the archive.

*Note: the DHCP settings page screenshot from the build session was intentionally not published — it was taken mid-troubleshooting (before the DHCP takeover succeeded) and displayed public IPv6 addresses. The successful DHCP outcome is evidenced by image 01 (client lease at 10.0.0.104).*

# AdGuard Home — Network-Wide DNS Filtering and DHCP Takeover

A completed home network project: AdGuard Home deployed on a Linux Mint host to provide network-wide DNS filtering for every device on the network, with DHCP service moved from the ISP gateway to AdGuard Home itself after the gateway proved unable to hand out a custom DNS server.

> **Project owner:** Cody Smith
> **Focus areas:** Linux administration, DNS/DHCP fundamentals, service troubleshooting, network documentation
> **Core platform:** Linux Mint, AdGuard Home (systemd service)
> **Status:** **COMPLETE — live and serving the network as of December 13, 2026. Phase 2 (host hardening, WireGuard VPN, Suricata IDS) also COMPLETE the same day — see below.**

> **Scope note:** Unlike a sandboxed lab, this project was implemented on a real, in-use home network. That is stated plainly on purpose: the design decisions, the troubleshooting, and the limitations below all come from a live change with real clients depending on it, performed step by step with verification at each stage.

## Why I Built This

The goal was a single control point for DNS on the home network: every device's queries filtered against blocklists, with query logs providing visibility into what devices on the network are actually asking to reach. It also served as hands-on practice in the fundamentals behind help desk and IAM work — DNS, DHCP, Linux services, and methodical troubleshooting.

A design constraint shaped the whole build: the ISP gateway (Xfinity) does **not** allow a custom DNS server to be set in its DHCP options. Pointing devices at AdGuard one by one would have left gaps. The solution was a DHCP takeover — disable the gateway's DHCP server and let AdGuard Home's built-in DHCP server hand out leases that name AdGuard itself as the DNS server. Every device that joins or renews then uses filtered DNS automatically.

## What Was Built

| Component | Detail |
|---|---|
| Host | Laptop running Linux Mint, connected to the LAN |
| DNS service | AdGuard Home, installed via the official install script and running as a systemd service |
| Server addressing | Static IP assigned in the OS before DHCP was enabled (`<DNS_SERVER_IP>`) |
| Gateway | ISP gateway at `<GATEWAY_IP>`; its DHCP server disabled as part of the design |
| DHCP service | AdGuard Home built-in DHCP server, scope `<DHCP_SCOPE_START>` – `<DHCP_SCOPE_END>`, deliberately excluding the server's own static address |
| Filtering | AdGuard Home blocklists; blocked queries visible in the dashboard and query log |
| Client migration | Clients moved to the new DHCP/DNS by lease renewal (or Wi-Fi toggle) — no per-device DNS configuration |

**Phase 2 — completed the same day** (full detail in the linked documents):

| Component | Detail |
|---|---|
| Host firewall | UFW, default deny incoming; DNS/dashboard/SSH reachable from the LAN only, DHCP open by necessity — [Phase 2 hardening](docs/phase-2-hardening.md) |
| Remote administration | OpenSSH, **key-only** (password auth disabled and verified refused), root login off |
| Patching | `unattended-upgrades`: security updates automatic, **no auto-reboot** by design |
| Backups | Dated config tarball, copied off-box, then automated via script + systemd timer (weekly, 28-day retention) |
| VPN | WireGuard server on the same host; full-tunnel phone client using AdGuard for DNS from anywhere; DDNS + ISP gateway port forward — [WireGuard VPN](docs/wireguard-vpn.md) |
| IDS | Suricata 7.0.3, detect-only, ET Open rules + a custom local rule, detection verified — [Suricata IDS](docs/suricata-ids.md) |

## Skills Demonstrated

- **Linux administration** — installing a network service from the vendor's script, managing it as a systemd unit (`systemctl status`), and configuring a static IP in the OS
- **DNS fundamentals** — resolver roles, upstream configuration, blocklist filtering, and reading query logs as evidence
- **DHCP fundamentals** — scopes, gateway and DNS options in a lease, lease renewal as a migration mechanism, and why the DNS server's own address must sit outside the dynamic scope
- **Port-conflict diagnosis** — identifying which process holds a port with `ss` before changing anything (see the [troubleshooting log](docs/troubleshooting-log.md))
- **Working within ISP gateway constraints** — recognizing when a consumer gateway cannot do what the design needs and redesigning around it instead of forcing it
- **Verification methodology** — proving the change worked from lease records and query logs, not from the fact that settings were saved (see [verification](docs/verification.md))
- **Honest documentation** — limitations, failure modes, and future work recorded as such, not hidden (see [limitations and next steps](docs/limitations-and-next-steps.md))
- **Firewall policy design** — default-deny UFW policy with per-service rules and documented rationale, including why DHCP cannot be source-restricted
- **SSH hardening** — key-only authentication via config drop-in, with the negative case tested (password login verified refused)
- **systemd timers and service automation** — unattended security updates with a deliberate no-auto-reboot policy, and a scheduled backup job (`Persistent=true`, retention enforced)
- **VPN design** — WireGuard tunnel addressing, NAT masquerade via `wg-quick` hooks, full-tunnel routing, DDNS with a credential handled without exposure, and disciplined private-key handling (keys never displayed; client delivered by QR code)
- **IDS deployment and log-driven troubleshooting** — Suricata with ET Open rules and a custom local rule; a "running but not capturing" fault diagnosed from zero-byte outputs, the daemon's actual command line, and its capture-thread errors (see [Suricata IDS](docs/suricata-ids.md))

## Repository Contents

| Document | Description |
|---|---|
| [Build Guide](docs/build-guide.md) | The full reproducible build: install, port 53 conflict and fix, setup wizard, static IP prerequisite, DHCP design, client migration. |
| [Phase 2 Hardening](docs/phase-2-hardening.md) | UFW policy and rationale, key-only SSH (plus the `cdrom` apt failure and the no-password-account lessons), unattended updates, and the backup design and automation. |
| [WireGuard VPN](docs/wireguard-vpn.md) | VPN design, key-handling discipline, port forward + DDNS (including the token-safe KO diagnosis), and the two-stage LAN/cellular verification. |
| [Suricata IDS](docs/suricata-ids.md) | IDS deployment plus the full "running but blind" troubleshooting case: symptom → evidence → root cause → fix → verified detection. |
| [Troubleshooting Log](docs/troubleshooting-log.md) | The real diagnostic trail from the build, written as dated lab notes. |
| [Verification](docs/verification.md) | How success was proven from leases and query logs, with the point-in-time verification snapshot. |
| [Limitations and Next Steps](docs/limitations-and-next-steps.md) | Single point of failure, the IPv6 bypass gap, and the roadmap — clearly separated from completed work. |
| [Interview Talking Points](docs/interview-talking-points.md) | Short explanations of the design decisions and lessons, in interview-ready form. |

## Scope and Limitations (Summary)

- This is a home network, not an enterprise environment — but it is a real network with real users, not a disposable lab.
- The AdGuard host is a **single point of failure**: if it goes down, DHCP and DNS go with it — and since Phase 2, the VPN and IDS live on the same host too. Mitigations are documented, not yet implemented.
- The gateway still advertises IPv6, so some devices may send some queries over an IPv6 DNS path that bypasses AdGuard. This gap is documented, not concealed.
- No credentials, public addresses, or live household traffic data are included. Examples use placeholders such as `<DNS_SERVER_IP>`, `<GATEWAY_IP>`, and `<DHCP_SCOPE_START>`.

Full detail in [Limitations and Next Steps](docs/limitations-and-next-steps.md).

## Security and Privacy Note

DNS query logs can reveal sensitive information about devices and user behavior. This repository documents the design, the build process, and the troubleshooting method; it does not publish live household query data. The verification snapshot in [Verification](docs/verification.md) is a point-in-time count taken during the build, included as evidence the filtering works — nothing more.

## Recruiter Summary

This project shows how I handle a real infrastructure change: identify the constraint (an ISP gateway that can't hand out custom DNS), redesign around it (DHCP takeover), stage everything before the cutover, diagnose problems by identifying the process involved before changing settings, and prove the result with leases and logs. The limitations are written down in the same repository as the successes, because both are part of operating a service.

# Limitations and Next Steps — AdGuard Home Build

This document records what the current build does **not** do, and what is planned next. Items under "Roadmap" are **not implemented** and are not claimed anywhere in this repository as completed work. Phase 2 (hardening, WireGuard VPN, Suricata IDS) was completed on December 13, 2026; those components appear below only where they carry their own caveats.

## Known Limitations

### 1. Single point of failure — now a bigger one

The host now provides **DNS, DHCP, the WireGuard VPN, and the Suricata IDS** for the network. If the host is powered off, crashes, or its network connection drops:

- Existing clients keep working until their leases expire, then cannot renew addresses.
- DNS resolution fails for clients pointing at the host, which reads as "the internet is down" even when the connection itself is fine.
- Remote access (VPN) and intrusion detection go down with everything else.

This was an accepted trade-off for a home network — the gateway could not deliver the design any other way — but concentrating four services on one laptop makes it the build's most important operational fact. The mitigations below matter more than they did in Phase 1.

**Mitigation options (evaluated, not yet implemented):**

- Keep the host on a small UPS so brief power events don't take down DNS/DHCP.
- Document a 2-minute fallback procedure (re-enable gateway DHCP, which restores gateway DNS defaults) for host failure.
- Longer term: a second low-power host running a standby DNS resolver, with DHCP failover handled manually.

### 2. IPv6 bypass gap

The ISP gateway still advertises IPv6 and its own DNS path over IPv6 (router advertisements / DHCPv6). A device that prefers IPv6 DNS can send some or all of its queries around AdGuard without anything appearing "broken" — IPv4 verification (see [Verification](verification.md)) does not cover this path.

**Candidate fixes (not yet implemented):**

- Disable IPv6 DNS advertisement on the gateway, if its firmware permits it.
- Serve an AdGuard IPv6 address via DHCPv6/RA, if the gateway permits custom values.
- Accept and monitor: use the AdGuard query log's client list as the check — a device that never appears is a device bypassing.

### 3. IDS visibility is limited to the host's own traffic

Suricata is deployed and its detection is verified (see [Suricata IDS](suricata-ids.md)), but the sensor only sees traffic on the host's own interface: the host's DNS/DHCP traffic and the outside leg of the VPN tunnel. It does **not** see other LAN devices' traffic, because nothing mirrors that traffic to it.

**Future fix (not implemented):** a managed switch with a mirror/SPAN port feeding the sensor — or a sensor placement in the traffic path. Until then, the IDS is a host-and-services sensor, not a network-wide one, and it is described that way everywhere in this repository.

### 4. Wi-Fi-connected server

The AdGuard host is connected over Wi-Fi rather than Ethernet. It works, and the static assignment is stable, but a wired connection is preferred for infrastructure: lower latency for every DNS query on the network, no dependence on Wi-Fi association state, and no DHCP/DNS outage if the wireless link renegotiates.

**Next step:** move the host to a wired connection and re-verify the static address, scope, and query flow afterward.

### 5. Visibility limits

- AdGuard sees DNS queries, not the content of encrypted traffic. Query logs show which domains devices ask about — nothing more.
- Devices or applications using hard-coded external resolvers or DNS-over-HTTPS to outside providers can bypass local DNS entirely. AdGuard's client list is the detection method; absence from it is a signal, not proof of inactivity.

### 6. One backup gap remains

The automated backup (see [Phase 2 hardening](phase-2-hardening.md)) covers AdGuard, the SSH drop-in, firewall rules, update policy, and — after a gap was caught and fixed — the WireGuard configuration. The **DDNS updater script and its cron entry** still live outside the tarball. A rebuild would restore the VPN but not the updater that keeps its hostname pointed at the house; recreating both is a documented two-minute manual step, listed here so it is not discovered mid-rebuild.

## Roadmap (Planned — Not Implemented)

These are the remaining items from the original home network defense design. WireGuard and Suricata were on this list and were **completed in Phase 2** — with the caveats recorded above. What is left:

| Phase | Item | Intended role |
|---|---|---|
| Next | Wired connection for the host | Remove the Wi-Fi dependency described above |
| Next | IPv6 gap closure | One of the candidate fixes above, verified the same way as the IPv4 build |
| Future | Managed switch with mirror/SPAN port | Feed the Suricata sensor the LAN traffic it currently cannot see |
| Future | Failure fallback procedure documented and tested | Deliberately disable the host once and prove the gateway-DHCP fallback restores service |

The related design work for the broader stack is documented in the companion `home-network-security-lab` project; this repository covers the build that is actually live.

## Maintenance Notes

- **Blocklists:** review periodically; an outdated list silently reduces filtering quality.
- **IDS rules:** re-run `suricata-update` periodically; a sensor with stale rules has the same quiet-decay problem as a stale blocklist — and after any rules or config change, re-prove detection with the local test rule (see [Suricata IDS](suricata-ids.md)).
- **Query log review:** spot-check the top-clients panel — a familiar device disappearing from it is the earliest sign of a bypass or a host problem.
- **Before changing anything network-wide:** the staging discipline used in this build (configure first, enable second, verify from client evidence) applies to every future change, because the network is in real use.

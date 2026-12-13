# Verification — AdGuard Home Build

The build was not considered done when the settings were saved. It was considered done when the network's own records showed clients using the new services. This document records the pre/post state and the evidence checked on December 13, 2026.

## Pre-State

| Item | Before |
|---|---|
| DHCP server | ISP gateway |
| DNS handed to clients | Gateway/ISP resolvers (gateway offers no custom DNS option) |
| DNS filtering | None network-wide |
| Query visibility | None |

## Post-State (Target)

| Item | After |
|---|---|
| DHCP server | AdGuard Home (gateway DHCP disabled) |
| DNS handed to clients | `<DNS_SERVER_IP>` (the AdGuard host) |
| DNS filtering | AdGuard Home blocklists, network-wide |
| Query visibility | AdGuard dashboard and query log |

## Evidence Checked

### 1. A client lease came from AdGuard's scope

The first test client (a desktop, `codys-pc`) reconnected after the cutover and received an address **inside the AdGuard DHCP scope** (`<DHCP_SCOPE_START>` – `<DHCP_SCOPE_END>`) — an address only AdGuard's DHCP server could have issued, since the gateway's DHCP was disabled and the scope is AdGuard's own definition. The client's DNS server was the AdGuard host, as designed.

*Why this matters:* the lease proves the DHCP takeover actually happened. A dashboard toggle saying "enabled" would not.

### 2. The client's DNS queries appear in AdGuard — all of them

At the first dashboard check after migration, the top-clients panel showed the test client as the source of **100% of recorded queries**. Its traffic was flowing through AdGuard, not around it.

### 3. Filtering is acting on real traffic

Point-in-time verification snapshot, first check after cutover:

| Metric | Value |
|---|---|
| DNS queries recorded | 59 |
| Queries blocked | 6 (≈10%) |
| Blocked threats / adult sites | 0 / 0 |

The blocked queries were real lookups from the client's own software — specifically, **telemetry/logging domains belonging to Grammarly** (its log and metrics endpoints), blocked by the filter lists. That is the strongest kind of verification available here: not a synthetic test domain queried on purpose, but ordinary client traffic being filtered exactly as the design intends.

*What this snapshot is and is not:* it is a point-in-time count from the first minutes after cutover, recorded as evidence the mechanism works. It is not a performance claim, a blocking-rate benchmark, or a statement about ongoing traffic.

### 4. Service state confirmed independently

Alongside the dashboard evidence, the AdGuard service was confirmed `active (running)` under systemd, and its listening sockets were confirmed with `ss` during the build (see the [troubleshooting log](troubleshooting-log.md)) — the same checks that caught the wizard/port-3000 issue earlier in the day.

## What Was Explicitly Not Claimed

- No uptime or reliability figures — the service had been live for minutes at verification time.
- No whole-network device census — clients migrate on lease renewal, so the verified client is proof of mechanism, and remaining devices were expected to follow on renewal or reconnect, not asserted as already migrated.
- No claim about IPv6 traffic — the IPv6 bypass gap is real and is recorded in [Limitations and Next Steps](limitations-and-next-steps.md), not papered over by an IPv4 success.

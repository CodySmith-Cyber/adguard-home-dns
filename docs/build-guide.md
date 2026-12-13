# Build Guide — AdGuard Home DNS Filtering with DHCP Takeover

This guide reproduces the build as it was actually performed on December 13, 2026, in the order it was performed. Placeholders are used throughout: `<DNS_SERVER_IP>` is the AdGuard host's static LAN address, `<GATEWAY_IP>` is the ISP gateway, and `<DHCP_SCOPE_START>` – `<DHCP_SCOPE_END>` is the DHCP scope.

**End state:** AdGuard Home provides DNS filtering and DHCP service for the whole LAN. The ISP gateway routes traffic but no longer assigns addresses or DNS.

---

## Step 1 — Install AdGuard Home on Linux Mint

AdGuard Home was installed with the official install script, which installs the binary and registers it as a systemd service:

```bash
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v
```

Verify the service exists and is running:

```bash
sudo systemctl status AdGuardHome --no-pager
```

Expected at this stage: `loaded`, `enabled`, `active (running)`. Note that a running service does **not** yet mean the web interface is reachable — the initial setup wizard must be completed first (Step 3), and until it is, the UI answers on port **3000**, not on the final admin port. This distinction caused real confusion during the build; see the [troubleshooting log](troubleshooting-log.md).

## Step 2 — Resolve the Port 53 Conflict

### The problem

DNS servers listen on port 53. On Linux Mint (and most systemd-based distributions), port 53 is already partially occupied by **systemd-resolved**, which runs a stub listener on `127.0.0.53:53` and `127.0.0.54:53`. AdGuard's setup wizard reports this as:

> "This port is already in use. Port 53 is often occupied by 'DNSStubListener' or 'systemd-resolved' services."

### Diagnosis before action

Identify the holder before changing anything:

```bash
sudo ss -tulnp | grep ':53'
```

In this build, the output showed `systemd-resolve` holding UDP and TCP on `127.0.0.53:53` and `127.0.0.54:53`. It also showed `avahi-daemon` on port **5353** — mDNS, a different service on a different port, and **not** part of the problem. Grep output that merely contains "53" is not evidence; the exact port and the owning process are what matter.

### The fix used: bind AdGuard to the specific LAN interface

The conflict only exists because binding to **all interfaces** includes the loopback addresses systemd-resolved is holding. The fix applied in this build:

- In the setup wizard's DNS step, set **Network interface** to the specific LAN interface (the one carrying `<DNS_SERVER_IP>`) instead of "All interfaces."
- Leave the port at **53**.

`127.0.0.53` is not an address on that interface, so there is nothing to conflict with — and the LAN address is the only address clients will ever query anyway.

### The alternative fix (documented, not used)

The distribution-level fix is to disable the systemd-resolved stub listener:

```ini
# /etc/systemd/resolved.conf.d/adguardhome.conf
[Resolve]
DNSStubListener=no
```

followed by pointing `/etc/resolv.conf` at the full resolver file and restarting `systemd-resolved`:

```bash
sudo mv /etc/resolv.conf /etc/resolv.conf.bak
sudo ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

This frees port 53 on all interfaces, but it changes the host's own resolver behavior to solve a problem the interface binding already solves. The interface binding was chosen as the smaller, more reversible change. (During this build the drop-in was in fact created and the service restarted, and the stub listener remained — another reason the diagnosis-first approach mattered: the wizard warning was re-checked against `ss` output rather than assumed fixed.)

## Step 3 — Complete the Initial Setup Wizard

With the service running, the wizard is reached at:

```
http://<DNS_SERVER_IP>:3000/install.html
```

(Use `http://`, not `https://` — the setup interface does not serve TLS, and a browser that auto-upgrades to HTTPS will report a generic "problem loading page.")

Wizard settings used:

| Setting | Value |
|---|---|
| Admin web interface | All interfaces, port 80 |
| DNS server | Specific LAN interface (per Step 2), port 53 |
| Admin account | Created during the wizard; credentials stored in a password manager, never in documentation |

After the wizard finishes, the dashboard lives at `http://<DNS_SERVER_IP>` (port 80) and port 3000 stops serving the installer.

## Step 4 — Static IP on the Server (Hard Prerequisite)

A DHCP server cannot itself depend on DHCP. If the AdGuard host's address ever changed, every client's DNS would point at a stale address and name resolution would fail network-wide. Before DHCP was touched, the host's address was made static **in the OS**:

- Network settings → the LAN connection → IPv4 method: **Manual**
- Address: `<DNS_SERVER_IP>`
- Netmask: `255.255.255.0`
- Gateway: `<GATEWAY_IP>`
- DNS (for the host itself): a public upstream resolver, automatic DNS off

Verified afterward with `hostname -I` and a general connectivity check from the host.

> AdGuard's DHCP page warns "The DHCP server requires a static IP address. We could not confirm that this network interface has one." AdGuard cannot always confirm a NetworkManager-managed static assignment from inside the application. The correct response is to verify the assignment in the OS — as above — not to trust or dismiss the warning blindly. See the [troubleshooting log](troubleshooting-log.md).

## Step 5 — DHCP Design and Cutover

### The constraint

The ISP gateway (Xfinity) does not expose an option to set a custom DNS server in its DHCP configuration. There was therefore no way to make the gateway hand out `<DNS_SERVER_IP>` as DNS. Options considered:

| Option | Assessment |
|---|---|
| Per-device manual DNS | Works per device, but new and unmanaged devices silently bypass filtering. Rejected as the primary design. |
| Gateway DHCP with custom DNS | Not supported by this gateway. Unavailable. |
| **AdGuard built-in DHCP (takeover)** | Gateway DHCP disabled; AdGuard issues leases naming itself as DNS. Every renewing/joining client is covered automatically. **Chosen.** |

### Scope design

AdGuard DHCP was configured — saved but **not yet enabled** — with:

| Setting | Value |
|---|---|
| Interface | The LAN interface carrying `<DNS_SERVER_IP>` |
| Gateway IP | `<GATEWAY_IP>` |
| Subnet mask | `255.255.255.0` |
| Scope | `<DHCP_SCOPE_START>` – `<DHCP_SCOPE_END>` |
| Lease time | Default (24 hours) |

The scope deliberately **excludes the server's own static address** (and the gateway's), so the DHCP server can never lease out an address that is already statically held.

### Cutover sequence

Order matters: two DHCP servers on one network cause conflicts, and zero DHCP servers strand clients as leases expire. The swap was done back to back:

1. **Stage** AdGuard DHCP (above) with the enable toggle still off.
2. In the gateway's admin interface (`http://<GATEWAY_IP>` → Gateway → Connection → Local IP Network), **disable the gateway's DHCP server** and save.
3. **Immediately** enable AdGuard's built-in DHCP server in the dashboard.
4. Expect a brief interruption while clients transition; clients recover on renewal.

A `dhcpv6` bind warning (port 546 already in use on the interface) appeared during staging. It was assessed as non-blocking: DHCPv6 was out of scope for this design, and IPv4 DHCP — the service being deployed — was unaffected. See the [troubleshooting log](troubleshooting-log.md).

## Step 6 — Client Migration

No per-device configuration was needed. Clients migrated by lease renewal:

- Fastest path: toggle Wi-Fi off/on (or reconnect), forcing an immediate renewal.
- Otherwise, devices pick up the new DHCP/DNS as their existing gateway-issued leases expire.

A migrated client should show: an address inside `<DHCP_SCOPE_START>` – `<DHCP_SCOPE_END>`, gateway `<GATEWAY_IP>`, and DNS server `<DNS_SERVER_IP>`. Verification of exactly that is in [Verification](verification.md).

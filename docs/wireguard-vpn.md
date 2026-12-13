# WireGuard VPN — Remote Access With AdGuard Filtering Anywhere

Phase 2 also added a WireGuard VPN server on the same Linux Mint host, completed and verified on December 13, 2026. The goal: from anywhere, the phone connects home through an encrypted tunnel, reaches the LAN, and — the point of building it on *this* host — uses AdGuard as its DNS, so the filtering and query-log visibility from the [main build](build-guide.md) apply on any network, not just at home.

## Design

| Element | Choice |
|---|---|
| Interface | `wg0` on the AdGuard host |
| Tunnel network | `10.8.0.0/24` — deliberately separate from the LAN subnet |
| Server tunnel address | `10.8.0.1` |
| Listen port | UDP **51820** |
| Client | One phone, tunnel address `10.8.0.2` |
| IP forwarding | Enabled on the host (`net.ipv4.ip_forward=1`) |
| NAT | Masquerade out the host's Wi-Fi interface, added/removed by `wg-quick` **PostUp/PostDown** iptables rules so the NAT only exists while the tunnel is up |
| Firewall | UFW allows `51820/udp` (the one internet-facing rule) and DNS from the tunnel interface |
| Client routing | **Full tunnel** — `AllowedIPs = 0.0.0.0/0` |
| Client DNS | The AdGuard server (`<DNS_SERVER_IP>`) |

**Why full tunnel:** the design goal was not just LAN access — it was that the phone's traffic on untrusted networks (public Wi-Fi) rides home encrypted, *and* that its DNS goes through AdGuard so filtering works everywhere. A split tunnel would have met the first goal only for LAN destinations and left the phone's ordinary browsing on whatever resolver the local network handed it.

**Why NAT masquerade:** the ISP gateway has no route to the tunnel subnet and no way to be given one, so tunnel traffic is NATed behind the host's LAN address — the same "redesign around the gateway" pattern as the DHCP takeover in Phase 1.

## Key Handling

Key discipline was treated as part of the build, not an afterthought:

- Server and client key pairs were generated **on the server**. Private keys were piped directly into root-only files (`chmod 600`) — at no point was a private key displayed on a screen.
- Config files were assembled with **placeholders** (e.g. `<SERVER_PUBLIC_KEY>`) and the real keys substituted in with `sed` reading from the key files, so private key material never appeared in terminal output, scrollback, or screenshots.
- The finished client config was delivered to the phone as a **QR code rendered in the terminal** (`qrencode`) and scanned by the WireGuard app — no config file was emailed, messaged, or stored in cloud storage.
- Only public keys were ever visible in the open, and none are reproduced in this repository (`<SERVER_PUBLIC_KEY>`, `<CLIENT_PUBLIC_KEY>`).

## Reachability: Port Forward and DDNS

Two outside pieces had to line up before the tunnel could work from the internet:

1. **Port forward** on the ISP gateway: UDP 51820 → the server. On this gateway the setting lives in the ISP's app rather than the local admin page.
2. **Dynamic DNS**, because the home public IP can change. A neutral DuckDNS subdomain (`<DDNS_HOSTNAME>`) was registered, and the host updates it with a small script run by **cron every 10 minutes**.

**The DDNS token was handled as a credential throughout:** it was typed directly into the script in a local editor on the host — never sent through chat, never shown on a shared screen, and it does not appear in this repository.

### Diagnosing a failed update without exposing the token

The first update attempt returned **`KO`** (DuckDNS's failure response). The problem had to be found without printing the token anywhere. Two checks did it:

- Print only the `domains=` field of the update URL — confirmed it matched the registered subdomain exactly.
- Measure the **length** of the token string in the file: a DuckDNS token is a fixed-format UUID, so the expected length is exact (36 characters, +1 for the trailing newline = 37). The measured length was wrong, proving the paste into the editor had been corrupted — without ever displaying the token itself.

The token was re-pasted carefully, the script re-run, and the response was **`OK`**. Checking the *shape* of a secret rather than its content is a habit worth keeping anywhere logs and screenshots are shared.

## Verification — Two Stages

**Stage 1 — LAN handshake.** With the phone on home Wi-Fi and the endpoint set to the server's LAN address, the tunnel came up: the server's `wg show` reported the peer with the phone's LAN address as its endpoint, a **latest handshake seconds old**, and transfer counters moving. This proved the cryptography and configs before any internet variables were introduced.

**Stage 2 — the real test.** The phone's endpoint was changed to `<DDNS_HOSTNAME>:51820`, Wi-Fi was turned **off** (cellular only), and the tunnel was reconnected. The server then showed:

- A fresh handshake with the endpoint now being the home **public IP** — the phone was arriving through the port forward from outside the network
- Transfer counters at **3.21 MiB received / 36.16 MiB sent** at the first check — real full-tunnel traffic, not a idle handshake

Both stages matter: stage 1 isolates config errors from reachability errors, and stage 2 is the only test that actually represents how the VPN will be used.

## Notes and Limits

- One client is configured. Adding a client means a new key pair, a new tunnel address, and a new peer block — the process above is the template.
- The tunnel's availability inherits the host's single-point-of-failure status (see [limitations](limitations-and-next-steps.md)): if the host is down, there is no VPN — and no DNS or DHCP either.
- WireGuard is quiet by design: with no valid key, the server does not respond to probes at all, which is why the single open UDP port is an acceptable exposure.

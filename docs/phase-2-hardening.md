# Phase 2 — Host Hardening

Phase 1 (see the [build guide](build-guide.md)) made the Linux Mint host the network's DNS and DHCP server. That promotion changed its risk profile: a machine the whole network depends on should not be reachable on unnecessary ports, should not accept password logins, should patch itself, and should be rebuildable from a backup. Phase 2 — completed the same day, December 13, 2026 — addressed all four, in that order. Each step was verified after it was made.

## 1. Host Firewall (UFW)

UFW was enabled with a default-deny posture:

| Policy / rule | Setting | Rationale |
|---|---|---|
| Default incoming | **deny** | The host only answers what it deliberately serves |
| Default outgoing | allow | The host needs upstream DNS, package repositories, and update checks |
| Port 53 (TCP + UDP) | allow from the LAN subnet only | DNS is for this network's devices, nobody else |
| Port 80 (TCP) | allow from the LAN subnet only | The AdGuard dashboard is an admin interface; LAN-only |
| Port 22 (TCP) | allow from the LAN subnet only | SSH administration, LAN-only (see below) |
| Port 67 (UDP) | allow from **anywhere** | Deliberate exception — see below |

**The DHCP exception, and why it is not a mistake:** DHCP requests originate from devices that do not have an IP address yet. They broadcast from `0.0.0.0`, so a rule restricting port 67 to the LAN subnet would never match the very requests the service exists to answer. Port 67 therefore cannot be source-restricted without breaking DHCP. It is the one intentionally open rule, it is UDP-only, and the DHCP server itself only issues leases inside its configured scope.

**Verification:** from a LAN client after the firewall was enabled — the AdGuard dashboard loaded, and a query for a known blocked ad domain through `<DNS_SERVER_IP>` returned `0.0.0.0`, proving DNS still answered *through* the firewall and filtering still worked.

## 2. SSH — Key-Only Administration

OpenSSH server was installed so the host can be administered from a desk machine instead of at its own keyboard. Password authentication was then removed entirely:

- An **ed25519 key pair** was generated on the Windows client; only the public key was placed on the server.
- A drop-in at `/etc/ssh/sshd_config.d/` sets:
  - `PasswordAuthentication no`
  - `KbdInteractiveAuthentication no`
  - `PermitRootLogin no`
- **Verification, both directions:** a fresh login from the client using the key succeeded, and a login attempt forcing password authentication was refused with `Permission denied (publickey)`. Testing the negative case matters — "passwords off" is a claim until a password login actually fails.

### Lesson 1: a failed `apt update` silently cancels a chained install

The first install attempt appeared to run but the `ssh` unit did not exist afterward. The cause: the commands were chained with `&&`, and `apt update` had failed on a leftover **`cdrom://` install-media repository** entry (the OS install media still listed as a package source, with no Release file). Because the update step failed, the install step never executed. Fix: comment out the `cdrom` source, re-run the update cleanly, then install. Takeaway: when a chained command produces a missing-unit error, check whether the *first* link in the chain failed before debugging the last one.

### Lesson 2: an account with no password cannot enroll a key over SSH

Key enrollment normally authenticates once with the account password to install the public key. This server's account had **no password set at all**, which makes password-based SSH login impossible and blocks that enrollment path — the password had to be set on the account first (at the console), after which enrollment proceeded normally. (No password values are recorded anywhere in this repository.)

## 3. Unattended Security Updates

`unattended-upgrades` was enabled with a deliberately conservative policy:

- Package lists refresh daily; the **security pocket installs automatically**.
- Weekly autoclean so cached packages do not consume the disk.
- **No automatic reboot — on purpose.** This host is the network's DNS and DHCP server; an unplanned self-reboot takes down name resolution for every device. Kernel updates that need a reboot wait for a human to pick the moment.

The timer's next scheduled run was confirmed in `systemctl list-timers` output rather than assumed from the configuration file.

## 4. Backups — Manual First, Then Automated

**What gets backed up** (a single dated tarball):

- `AdGuardHome.yaml` and the AdGuard **data directory** (leases, filters, statistics)
- The SSH hardening drop-in
- The UFW rule set
- The unattended-upgrades configuration
- *(Added later — see below)* the WireGuard configuration directory

**Process:**

1. The tarball was created manually first and its **contents listed** to prove the right files were inside — a backup that has never been inspected is a hope, not a backup.
2. A copy was pulled **off the host** to the Windows PC with `scp`. A backup stored only on the machine it protects is half a backup.
3. Only then was it automated: a small script plus a **systemd timer** — Sundays at 03:00, `Persistent=true` (a missed run catches up at next boot), with 28-day retention enforced by the script.

### The gap that was caught — and fixed

When the WireGuard VPN was added later the same day (see [WireGuard VPN](wireguard-vpn.md)), the backup did not initially include the WireGuard configuration — a rebuild would have restored DNS/DHCP but silently lost the VPN and its keys. The tar list in the script was extended and a fresh backup was taken and re-copied off-box the same day. The lesson is procedural: **every new service added to a host is also a backup-scope change**, and it is easy to miss if nobody asks the question out loud.

**Known residual gap:** the DDNS updater script and its cron entry (see the WireGuard document) live in the user account, outside the backup tar. On a rebuild they would be recreated manually — a two-minute job, documented here so it is a known step rather than a surprise.

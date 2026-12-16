---
type: Observation
title: Update system state memory
description: Updating host infrastructure and networking configuration details
resource: agentmemory://observation/obs_mxoxntsx_848f097a9e80
tags: ["Debian trixie", "AppArmor AF_UNIX denial", "podman aardvark-dns", "nftables input chain", "Postfix Gmail relay", "cgroupv2 memory-swappiness", "observation"]
timestamp: 2026-12-15T16:45:54.465037+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 7
confidence: 1
---
# Summary

The system memory was updated to reflect critical post-upgrade configurations for Debian 13 trixie. This includes specific AppArmor workarounds for Podman, nftables requirements for container networking, and Postfix relay settings.

## Facts
- Host pve.root upgraded to Debian 13 trixie, PVE 9.2.24, kernel 7.0.14-26-pve, and ZFS 2.4.4.
- 48 python3-* packages (epoch-100) are unupdatable due to lack of repo version.
- Containers require apparmor=unconfined because trixie AppArmor denies AF_UNIX in old podman profiles.
- Backup location: /dpool/backup/pre-trixie-2026-10-28-1503.
- Podman DNS (aardvark) requires nftables rules to ACCEPT podman bridge interfaces (iifname podman*, veth*) or DNS is dropped.
- dnsmasq requires bind-dynamic to free port 53 wildcard bind for aardvark.
- Postfix relays via Gmail using credentials in /var/lib/postfix-gmail/sasl_passwd (0600).
- pve.local is equivalent to pve.root (10.1.2.1).

## Concepts
- Debian trixie
- AppArmor AF_UNIX denial
- podman aardvark-dns
- nftables input chain
- Postfix Gmail relay
- cgroupv2 memory-swappiness

## Files
- `/dpool/backup/pre-trixie-2026-10-28-1503`
- `/etc/nftables.conf`
- `/var/lib/postfix-gmail/sasl_passwd`

_Importance: 7 · Confidence: 1_

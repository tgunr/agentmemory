---
type: discovery
title: Skill Discovery: network-infrastructure
description: Detailed MikroTik RouterOS and networking procedures
resource: agentmemory://observation/obs_mx9hlnl1_ac80bb927dc6
tags: ["MikroTik RouterOS", "dst-nat", "hairpin NAT", "src-nat masquerade", "firewall filter rules", "nftables", "SMB connectivity", "discovery"]
timestamp: 2026-12-04T21:19:46.597977+00:00
source: agentmemory
session_id: 20261204_151930_11de85
importance: 6
confidence: 1
---
# Summary

The agent retrieved the 'network-infrastructure' skill documentation. This provides essential technical procedures for configuring MikroTik port forwarding, hairpin NAT, and firewall filtering, which are critical for managing external service exposure and internal LAN connectivity.

## Facts
- MikroTik RouterOS requires both dst-nat and forward accept for WAN services.
- Hairpin NAT requires both dst-nat and src-nat masquerade to prevent asymmetric routing/client rejection.
- Order of firewall rules is critical; use `place-before` to avoid rules being blocked by existing drop rules.
- SSH access to MikroTik is configured via `ssh mikrotik` alias.
- Scope includes nftables debugging on PVE/Debian and SMB connectivity issues.

## Concepts
- MikroTik RouterOS
- dst-nat
- hairpin NAT
- src-nat masquerade
- firewall filter rules
- nftables
- SMB connectivity

_Importance: 6 · Confidence: 1_

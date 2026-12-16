---
type: discovery
title: Skill Discovery: Network Infrastructure
description: Reviewing MikroTik RouterOS and nftables networking procedures
resource: agentmemory://observation/obs_mw506ohx_e50cd4c453c1
tags: ["MikroTik RouterOS", "dst-nat", "src-nat masquerade", "hairpin NAT", "nftables", "port forwarding", "discovery"]
timestamp: 2026-11-06T13:21:27.424337+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'network-infrastructure' skill set, which contains technical procedures for MikroTik RouterOS configuration, specifically focusing on NAT, port forwarding, and hairpin NAT setup, as well as nftables debugging.

## Facts
- MikroTik SSH access via `ssh mikrotik` alias.
- Port forwarding requires both `dst-nat` and `forward accept` rules.
- Hairpin NAT requires both `dst-nat` and `src-nat masquerade` to prevent client/server IP mismatch.
- Rules must be placed before the WAN drop rule using `place-before` to avoid being dead code.
- Infrastructure includes PVE/Debian servers with `nftables` and Mac SMB connectivity.

## Concepts
- MikroTik RouterOS
- dst-nat
- src-nat masquerade
- hairpin NAT
- nftables
- port forwarding

## Files
- `~/.ssh/config`

_Importance: 5 · Confidence: 1_

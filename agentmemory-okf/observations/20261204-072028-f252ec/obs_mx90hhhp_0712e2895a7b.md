---
type: discovery
title: Skill Discovery: network-infrastructure
description: Retrieving MikroTik RouterOS and networking configuration procedures
resource: agentmemory://observation/obs_mx90hhhp_0712e2895a7b
tags: ["MikroTik RouterOS", "dst-nat", "hairpin NAT", "src-nat masquerade", "firewall filter rules", "nftables", "port forwarding", "discovery"]
timestamp: 2026-12-04T13:20:38.605896+00:00
source: agentmemory
session_id: 20261204_072028_f252ec
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'network-infrastructure' skill documentation, which provides specific procedures for MikroTik RouterOS port forwarding, hairpin NAT configuration, and nftables debugging. This information is critical for managing WAN exposure and local network connectivity to internal services.

## Facts
- MikroTik RouterOS requires dst-nat + forward accept for WAN service exposure.
- Hairpin NAT requires both dst-nat and src-nat masquerade to function for internal clients hitting the WAN IP.
- Rules must be placed before the final WAN drop rule using `place-before` to avoid dead code.
- SSH access to MikroTik is configured via alias `ssh mikrotik` in `~/.ssh/config`.

## Concepts
- MikroTik RouterOS
- dst-nat
- hairpin NAT
- src-nat masquerade
- firewall filter rules
- nftables
- port forwarding

## Files
- `~/.ssh/config`

_Importance: 5 · Confidence: 1_

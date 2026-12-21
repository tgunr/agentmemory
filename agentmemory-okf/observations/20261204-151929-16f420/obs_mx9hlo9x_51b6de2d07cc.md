---
type: subagent
title: network-infrastructure skill viewed — MikroTik RouterOS networking docs
description: skill_view returned version 1.3.0 documentation for network-infrastructure
resource: agentmemory://observation/obs_mx9hlo9x_51b6de2d07cc
tags: ["MikroTik RouterOS", "hairpin NAT", "dst-nat", "src-nat masquerade", "firewall forward filter place-before ordering", "subagent"]
timestamp: 2026-12-04T21:19:47.493447+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 5
confidence: 1
---
# Summary

The agent viewed the network-infrastructure skill, which documents MikroTik RouterOS procedures for WAN port forwarding, hairpin NAT for LAN-to-public-IP access, forward filter rule ordering with place-before, and nftables host-firewall debugging on PVE/Debian. The key architectural point is that hairpin NAT needs src-nat masquerade in addition to dst-nat, and forward accept rules must be inserted above the WAN drop rule to remain effective.

## Facts
- Skill name: network-infrastructure, version 1.3.0, author: Hermes Agent
- Tags: mikrotik, routeros, firewall, nat, port-forward, networking, nftables, samba, smb, connectivity, tcpdump
- SSH access: ssh mikrotik (alias in ~/.ssh/config)
- Port forwarding requires dst-nat rule plus forward accept rule placed before the WAN drop rule using place-before
- Hairpin NAT requires both dst-nat redirect and src-nat masquerade so internal server replies route back through the router
- Without masquerade, the internal server replies directly with source=INTERNAL_IP and the LAN client rejects the mismatched reply
- Appended forward rules land below the final WAN drop rule and become dead code; explicit place-before ordering is required

## Concepts
- MikroTik RouterOS
- hairpin NAT
- dst-nat
- src-nat masquerade
- firewall forward filter place-before ordering

_Importance: 5 · Confidence: 1_

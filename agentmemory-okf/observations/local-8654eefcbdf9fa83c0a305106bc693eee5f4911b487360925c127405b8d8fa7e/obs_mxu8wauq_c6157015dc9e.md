---
type: CommandRun
title: Network/firewall diagnostics on mini and pve
description: Checked mini route, SSH peers, and nft input chain
resource: agentmemory://observation/obs_mxu8wauq_c6157015dc9e
tags: ["network diagnostics", "nftables", "SSH peers", "commandrun"]
timestamp: 2026-12-19T09:59:16.466949+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

Ran diagnostics across mini.local and pve to inspect routing, active SSH peers, and firewall input rules. Mini reaches pve over en1, pve has multiple SSH sessions, and the firewall allows selected LAN services before a final logged drop.

## Facts
- mini.local en1 address is 192.168.88.7
- Route to pve at 192.168.88.2 uses interface en1
- pve has established SSH connections from 10.1.2.7 and 192.168.88.7/128
- nft input chain ends with a logged drop rule after accept rules
- LAN access is allowed to ports 3111 and 3113 for AgentMemory REST+viewer

## Concepts
- network diagnostics
- nftables
- SSH peers

_Importance: 4 · Confidence: 1_

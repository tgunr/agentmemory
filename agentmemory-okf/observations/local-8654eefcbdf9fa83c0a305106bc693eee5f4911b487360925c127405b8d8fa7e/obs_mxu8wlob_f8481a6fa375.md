---
type: CommandRun
title: Reloaded nftables and verified AgentMemory firewall rules
description: Applied /etc/nftables.conf and confirmed LAN access rules for ports 3111 and 3113
resource: agentmemory://observation/obs_mxu8wlob_f8481a6fa375
tags: ["nftables", "firewall rules", "AgentMemory", "commandrun"]
timestamp: 2026-12-19T09:59:30.491110+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

The nftables firewall configuration was reloaded without errors. Verification of the inet filter input chain confirmed that AgentMemory REST and viewer access is allowed from the 192.168.88.0/24 LAN on TCP ports 3111 and 3113 via eno1.

## Facts
- nftables configuration was reloaded successfully with exit code 0
- Verified rule: iifname "eno1" ip saddr 192.168.88.0/24 tcp dport { 3111, 3113 } accept comment "AgentMemory REST+viewer from LAN"
- The AgentMemory rule appears at two locations in the filtered input chain output, lines 60 and 83

## Concepts
- nftables
- firewall rules
- AgentMemory

## Files
- `/etc/nftables.conf`

_Importance: 4 · Confidence: 1_

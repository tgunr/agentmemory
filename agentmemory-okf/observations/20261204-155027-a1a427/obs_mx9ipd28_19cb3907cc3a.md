---
type: subagent
title: Viewed network-infrastructure skill documentation
description: skill_view tool returned skill definition and usage guide
resource: agentmemory://observation/obs_mx9ipd28_19cb3907cc3a
tags: ["MikroTik RouterOS", "port forwarding / dst-nat", "hairpin NAT", "firewall rule ordering / place-before", "nftables", "subagent"]
timestamp: 2026-12-04T21:50:39.200899+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook captured a skill_view invocation for the network-infrastructure skill. The output returned the full skill markdown documenting MikroTik RouterOS port forwarding, hairpin NAT, firewall rule ordering, and related networking troubleshooting topics. This matters because it establishes the reference procedures used for WAN service exposure and LAN connectivity debugging.

## Facts
- Tool: skill_view, skill name: network-infrastructure, version: 1.3.0, author: Hermes Agent
- Tags: mikrotik, routeros, firewall, nat, port-forward, networking, nftables, samba, smb, connectivity, tcpdump
- SSH access alias: ssh mikrotik (defined in ~/.ssh/config)
- Port forwarding requires dst-nat rule plus forward accept rule with place-before to sit above the WAN drop rule
- Hairpin NAT requires both dst-nat redirect and src-nat masquerade so internal clients can reach services via public IP
- Skill covers MikroTik RouterOS, nftables host firewall on PVE/Debian, and Mac SMB/dedicated-link connectivity issues

## Concepts
- MikroTik RouterOS
- port forwarding / dst-nat
- hairpin NAT
- firewall rule ordering / place-before
- nftables

## Files
- `~/.ssh/config`

_Importance: 5 · Confidence: 1_

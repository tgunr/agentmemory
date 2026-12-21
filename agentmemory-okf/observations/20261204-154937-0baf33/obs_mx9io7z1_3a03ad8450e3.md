---
type: discovery
title: Viewed network-infrastructure skill documentation
description: skill_view call for MikroTik RouterOS networking tasks
resource: agentmemory://observation/obs_mx9io7z1_3a03ad8450e3
tags: ["MikroTik RouterOS", "hairpin NAT", "dst-nat port forwarding", "firewall rule ordering place-before", "nftables", "discovery"]
timestamp: 2026-12-04T21:49:45.949576+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 4
confidence: 1
---
# Summary

The agent retrieved the network-infrastructure skill documentation (v1.3.0) via skill_view, which documents MikroTik RouterOS networking procedures including WAN port forwarding, hairpin NAT, and firewall rule ordering. This matters because it establishes the canonical procedures for exposing WAN services and enabling LAN-to-public-IP access, with explicit warnings that forward accept rules must use place-before to avoid being shadowed by drop rules.

## Facts
- Skill: network-infrastructure v1.3.0, author Hermes Agent, status ok, duration 318ms
- Tags: mikrotik, routeros, firewall, nat, port-forward, networking, nftables, samba, smb, connectivity, tcpdump
- SSH access: `ssh mikrotik` alias in ~/.ssh/config
- WAN port forwarding requires dst-nat rule plus forward accept rule with explicit place-before ordering above the WAN drop rule
- Hairpin NAT requires both dst-nat (LAN subnet to WAN IP) and src-nat masquerade so internal clients can reach services via the public IP
- Masquerade is critical because without it the server replies directly to the LAN client with a mismatched source address

## Concepts
- MikroTik RouterOS
- hairpin NAT
- dst-nat port forwarding
- firewall rule ordering place-before
- nftables

## Files
- `~/.ssh/config`

_Importance: 4 · Confidence: 1_

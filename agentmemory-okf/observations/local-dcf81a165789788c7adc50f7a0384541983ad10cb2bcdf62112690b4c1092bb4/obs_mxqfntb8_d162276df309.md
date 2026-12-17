---
type: CommandRun
title: Failed nftables rule insertion on PVE
description: Attempting to open port 9120 via SSH
resource: agentmemory://observation/obs_mxqfntb8_d162276df309
tags: ["nftables", "firewall rule insertion", "SSH remote command execution", "network security", "commandrun"]
timestamp: 2026-12-16T17:57:33.092387+00:00
source: agentmemory
session_id: local-dcf81a165789788c7adc50f7a0384541983ad10cb2bcdf62112690b4c1092bb4
importance: 5
confidence: 1
---
# Summary

The attempt to insert a new nftables rule to allow TCP traffic on port 9120 via interface eno2 failed due to a syntax error. The error suggests the parser expected a quoted string for the comment or had issues with the position argument. Current firewall state shows existing drop rules occupying similar positions.

## Facts
- Command: ssh pve.local 'sudo nft insert rule inet filter input position 65 iifname "eno2" tcp dport 9120 counter accept comment "9120 to PVE via MikroTik"'
- Error: syntax error in nftables command, specifically near the comment/positioning logic
- Verification shows existing DROP IN rules at handles 65 and 130

## Concepts
- nftables
- firewall rule insertion
- SSH remote command execution
- network security

_Importance: 5 · Confidence: 1_

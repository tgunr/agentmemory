---
type: discovery
title: nftables firewall rules examined for SSH and AgentMemory access
description: Terminal command read lines 42-125 of /etc/nftables.conf
resource: agentmemory://observation/obs_mxu8yusp_fb739912f00b
tags: ["nftables firewall configuration", "packet filtering rules", "SSH access control", "AgentMemory network access", "discovery"]
timestamp: 2026-12-19T10:01:15.625300+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command inspected /etc/nftables.conf lines 42-125 to verify firewall rules governing SSH access and AgentMemory service ports. The output confirms a drop-all input policy with explicit accepts for SSH on eno1, AgentMemory REST+viewer on ports 3111/3113 from the 192.168.88.0/24 LAN subnet, and a logging drop rule. Forward and output chains use accept policies.

## Facts
- Chain input has policy drop on interface eno1
- SSH on eno1 accepts tcp dport 22
- AgentMemory REST+viewer from LAN accepts tcp dport 3111, 3113 from 192.168.88.0/24
- DROP IN counter logs and drops packets with prefix "DROP IN: " group 5
- Chain forward policy accept; chain output policy accept; chain inline forward priority filter + 10 policy accept

## Concepts
- nftables firewall configuration
- packet filtering rules
- SSH access control
- AgentMemory network access

## Files
- `/etc/nftables.conf`

_Importance: 5 · Confidence: 1_

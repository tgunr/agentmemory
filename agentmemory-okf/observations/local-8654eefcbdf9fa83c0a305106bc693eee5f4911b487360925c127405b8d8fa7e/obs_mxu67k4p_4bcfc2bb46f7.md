---
type: CommandRun
title: nftables input chain inspected
description: Firewall rules for inet filter input, default drop policy
resource: agentmemory://observation/obs_mxu67k4p_4bcfc2bb46f7
tags: ["nftables", "firewall rules", "default deny", "commandrun"]
timestamp: 2026-12-19T08:44:02.857059+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

The command inspected the active nftables input chain and showed a default-drop firewall with explicit allow rules for selected services, interfaces, and source networks. The output includes loopback protection, LAN service access, and truncated additional rules beyond the first 50 lines.

## Facts
- Command run in /home/davec: sudo nft list chain inet filter input piped through head -50.
- Chain input has type filter, hook input, priority filter, and policy drop.
- MariaDB TCP port 3306 is accepted on eno1, including from 98.96.55.218.
- Established and related connections are accepted; invalid connections are counted and dropped.
- Loopback traffic is accepted, while non-loopback access to 127.0.0.0/8 or ::1 is logged and dropped.
- Port 9120 for the Hermes webapp is dropped for non-loopback interfaces.
- Traffic is accepted on eno2, eno3, eno4, vmbr0, podman interfaces, and veth interfaces.
- LAN 192.168.88.0/24 has rules for SMB, NetBIOS, SSH on port 22, and Atuin sync on port 8888.
- Public-facing rules include HTTP on port 80 and HTTPS on port 443.
- The displayed output was truncated after 50 lines.

## Concepts
- nftables
- firewall rules
- default deny

_Importance: 5 · Confidence: 1_

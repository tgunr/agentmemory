---
type: CommandRun
title: Network interface status check via SSH
description: Executing ifup on eno4 on remote Proxmox host
resource: agentmemory://observation/obs_mvtm49q9_4346ff4eaab6
tags: ["network interface configuration", "ifupdown2", "link layer connectivity", "Proxmox networking", "commandrun"]
timestamp: 2026-10-29T14:02:12.414146+00:00
source: agentmemory
session_id: local-b0b7f75c086ce185d35286bbd7e05f3113b36825afff88a3ffe48e7a15a21555
importance: 5
confidence: 1
---
# Summary

Attempted to bring up network interface eno4 on the remote host pve.root. While the ifup command reported success, the interface remains DOWN with no carrier detected, suggesting a physical or link-layer issue.

## Facts
- Command 'ifup eno4' returned exit code 0 (success)
- Interface eno4 state: DOWN (ac:1f:6b:8d:36:23) with NO-CARRIER
- Interface vmbr0 state: DOWN
- Wildcard match for /usr/lib/tmpfiles.d/ifupdown2* failed in zsh

## Concepts
- network interface configuration
- ifupdown2
- link layer connectivity
- Proxmox networking

## Files
- `/usr/lib/tmpfiles.d/ifupdown2*`
- `/etc/tmpfiles.d/*network*`

_Importance: 5 · Confidence: 1_

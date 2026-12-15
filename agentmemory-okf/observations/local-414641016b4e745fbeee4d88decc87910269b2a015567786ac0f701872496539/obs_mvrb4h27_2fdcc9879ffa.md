---
type: CommandRun
title: Network connectivity and SSH probe
description: Checking availability of common ports and SSH access on pve.root
resource: agentmemory://observation/obs_mvrb4h27_2fdcc9879ffa
tags: ["network connectivity", "port scanning", "ssh connection refused", "commandrun"]
timestamp: 2026-10-27T23:18:53.785272+00:00
source: agentmemory
session_id: local-414641016b4e745fbeee4d88decc87910269b2a015567786ac0f701872496539
importance: 4
confidence: 1
---
# Summary

The user attempted to diagnose connectivity issues by scanning specific ports on a local IP and then attempting an SSH connection to the pve.root host. All scanned ports were closed, and the SSH connection was explicitly refused by the target host.

## Facts
- Ports 22, 445, 8006, 111, and 3306 are closed on 192.168.88.2
- SSH connection to pve.root (resolved to 10.1.2.1) failed with 'Connection refused'
- The SSH command used a 10-second ConnectTimeout and BatchMode

## Concepts
- network connectivity
- port scanning
- ssh connection refused

_Importance: 4 · Confidence: 1_

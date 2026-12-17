---
type: CommandRun
title: Verify FreePBX version via SSH
description: Checking FreePBX utility version on remote hosts
resource: agentmemory://observation/obs_mxqn0wbo_5a41db966802
tags: ["FreePBX", "SSH jump host", "Proxmox VE", "remote command execution", "commandrun"]
timestamp: 2026-12-16T21:23:40.836723+00:00
source: agentmemory
session_id: local-2f43f541aadf406ee7b0783171da784fbb5c9972e5f4887fb9b70ff9562e61e7
importance: 4
confidence: 1
---
# Summary

The agent executed SSH commands to check the FreePBX version on both the direct target and via a Proxmox (PVE) jump host. Both connection paths are functional and returned the correct FreePBX version.

## Facts
- Target hostname is voip.carltontc.com
- FreePBX Utility version is 17.0.35
- Direct SSH to 192.168.88.230 was successful
- Jump host access via 10.1.2.1 (PVE) to 192.168.88.230 also verified successful

## Concepts
- FreePBX
- SSH jump host
- Proxmox VE
- remote command execution

## Files
- `192.168.88.230`

_Importance: 4 · Confidence: 1_

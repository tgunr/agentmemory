---
type: CommandRun
title: Checked disk usage and SMB mounts on macOS
description: Verified filesystem capacity and mounted Samba shares for user davec
resource: agentmemory://observation/obs_mu5iyuya_0f8f1997722b
tags: ["SMB/CIFS network mounts", "disk usage monitoring", "macOS filesystem", "commandrun"]
timestamp: 2026-09-17T12:47:50.568904+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

Ran df and mount commands to inspect disk space on /Users/davec/Downloads and list active Samba mounts. The system volume is nearly full at 96% capacity, while ten SMB shares are successfully mounted under /Volumes, all belonging to user davec on the SAMBA server.

## Facts
- /System/Volumes/Data is at 96% capacity with 73Gi available out of 1.8Ti
- Ten SMB shares are mounted from //davec@SAMBA/: ai, davec, alpha, beta, 3cl, www, mcp, zips, design, projects
- All SMB mounts are mounted by user davec with smbfs, nodev, nosuid options
- Command exit code was 0 with no errors

## Concepts
- SMB/CIFS network mounts
- disk usage monitoring
- macOS filesystem

## Files
- `/System/Volumes/Data`
- `/Users/davec/Downloads`

_Importance: 3 · Confidence: 1_

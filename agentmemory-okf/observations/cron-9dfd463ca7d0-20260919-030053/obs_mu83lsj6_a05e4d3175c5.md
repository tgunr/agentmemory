---
type: CommandRun
title: List mounted network volumes
description: Checking for specific mount points on the system
resource: agentmemory://observation/obs_mu83lsj6_a05e4d3175c5
tags: ["SMB mount", "network volume", "smbfs", "commandrun"]
timestamp: 2026-09-19T08:01:05.196186+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260919_030053
importance: 2
confidence: 1
---
# Summary

The user executed a grep command to identify specific mounted volumes. The output confirms that a Samba network share is successfully mounted at /Volumes/davec.

## Facts
- The volume '/Volumes/davec' is currently mounted via SMB.
- Mount source: //davec@SAMBA/davec
- Mount options include smbfs, nodev, and nosuid.

## Concepts
- SMB mount
- network volume
- smbfs

## Files
- `/Volumes/davec`

_Importance: 2 · Confidence: 1_

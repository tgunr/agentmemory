---
type: CommandRun
title: System disk and Time Machine status check
description: Investigating storage capacity and backup configuration
resource: agentmemory://observation/obs_mxfzxbbh_0737e60323ef
tags: ["Time Machine", "disk usage", "SMB mount", "macOS storage", "tmutil", "commandrun"]
timestamp: 2026-12-09T10:39:20.717143+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command sequence to inspect Time Machine configuration, backup status, disk usage, and local snapshots. This provides a baseline of the current storage environment and backup availability.

## Facts
- Time Machine destinations include a network SMB share (smb://davec@SAMBA._smb._tcp.local./TimeMachine) and a local mount at /Volumes/Time Machine
- Current Time Machine backup session status: Running = 0 (not running)
- Main data partition (/dev/disk3s5) at /System/Volumes/Data has 920Gi available (50% capacity)
- Multiple network shares are mounted from SAMBA (ai, davec, alpha, beta, 3cl, www)
- Several iOS Simulator runtimes are mounted via cryptexd

## Concepts
- Time Machine
- disk usage
- SMB mount
- macOS storage
- tmutil

## Files
- `/System/Volumes/Data`
- `/Volumes/Time Machine`

_Importance: 3 · Confidence: 1_

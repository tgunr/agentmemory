---
type: CommandRun
title: tmutil destinationinfo lists two Time Machine destinations
description: Terminal command to enumerate configured Time Machine backup targets
resource: agentmemory://observation/obs_mwz7w44a_a90ab900c9f1
tags: ["Time Machine", "tmutil", "backup destination", "SMB", "commandrun"]
timestamp: 2026-11-27T16:50:16.666801+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 4
confidence: 1
---
# Summary

The terminal command tmutil destinationinfo was run to list configured Time Machine backup destinations. It returned two destinations: a network SMB share and a locally mounted volume at /Volumes/Time Machine. This confirms both remote and local backup targets are configured and accessible.

## Facts
- Executed command: tmutil destinationinfo 2>&1
- Network destination: TimeMachine at smb://davec@SAMBA._smb._tcp.local./TimeMachine
- Local destination: Time Machine mounted at /Volumes/Time Machine
- Exit code 0, duration 541ms, no error

## Concepts
- Time Machine
- tmutil
- backup destination
- SMB

_Importance: 4 · Confidence: 1_

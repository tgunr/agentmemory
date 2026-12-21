---
type: CommandRun
title: Time Machine backup list retrieved
description: tmutil listbackups on a macOS Time Machine destination
resource: agentmemory://observation/obs_mwz7w4nl_a5283d5a403d
tags: ["macOS Time Machine", "tmutil listbackups", "backup enumeration", "Time Machine snapshots", "commandrun"]
timestamp: 2026-11-27T16:50:17.361212+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 2
confidence: 1
---
# Summary

A terminal command enumerated Time Machine backups on a macOS volume and returned a long sequence of dated backup directories. It succeeded, but the output was truncated after the 2026-11-19-042614 entry. This provides a snapshot of available backup points for inspection or recovery.

## Facts
- Executed a terminal command using tmutil listbackups with stderr redirected to stdout.
- Command completed successfully with status ok and no error in about 659 ms.
- Output listed Time Machine backup directories under /Volumes/.timemachine/EC08873A-E6DE-4847-97E7-553E801D180C.
- Backup entries use a timestamped directory name followed by the same timestamped name inside it.
- 33 backup paths are visible before output truncation, spanning 2026-08-14-195246 through 2026-11-19-042614.

## Concepts
- macOS Time Machine
- tmutil listbackups
- backup enumeration
- Time Machine snapshots

## Files
- `/Volumes/.timemachine/EC08873A-E6DE-4847-97E7-553E801D180C/2026-08-14-195246.backup/2026-08-14-195246.backup`
- `/Volumes/.timemachine/EC08873A-E6DE-4847-97E7-553E801D180C/2026-11-19-042614.backup/2026-11-19-042614.backup`

_Importance: 2 · Confidence: 1_

---
type: CommandRun
title: Started Time Machine backup and checked status
description: macOS tmutil automatic backup initiation and status check
resource: agentmemory://observation/obs_mxgp3w7j_362f85fa7d48
tags: ["macOS Time Machine", "tmutil", "backup status", "BackupPhase FindingChanges", "commandrun"]
timestamp: 2026-12-09T22:24:18.127728+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

An automatic Time Machine backup was started using tmutil. After waiting 45 seconds, status showed the backup still running in the FindingChanges phase. The command completed successfully with no error.

## Facts
- Ran a terminal command on macOS to start an automatic Time Machine backup with tmutil and then checked status after a 45-second wait.
- tmutil status output reported BackupPhase = FindingChanges and Running = 1, indicating the backup was still running.
- Command exited with code 0 and no error; total tool duration was 88192 ms against a 120-second timeout.

## Concepts
- macOS Time Machine
- tmutil
- backup status
- BackupPhase FindingChanges

_Importance: 3 · Confidence: 1_

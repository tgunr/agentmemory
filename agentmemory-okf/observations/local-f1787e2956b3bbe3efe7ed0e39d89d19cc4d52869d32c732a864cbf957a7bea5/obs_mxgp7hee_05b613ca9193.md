---
type: CommandRun
title: Time Machine backup status and snapshot log errors
description: macOS tmutil and backupd log diagnostics during an active backup
resource: agentmemory://observation/obs_mxgp7hee_05b613ca9193
tags: ["macOS Time Machine", "tmutil status", "backupd logging", "local APFS snapshots", "snapshot thinning/purging", "reference snapshot mount", "commandrun"]
timestamp: 2026-12-09T22:27:05.558584+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

A 120-second wait followed by tmutil status and backupd log inspection showed Time Machine still running in FindingChanges. Logs contained repeated snapshot API failures and a missing or reaped local snapshot needed as a reference, which can interrupt or slow Time Machine backups. The command itself completed successfully even though backupd logged errors.

## Facts
- After a 120-second sleep, tmutil status showed BackupPhase = FindingChanges and Running = 1.
- backupd logs from the last 5 minutes reported repeated fs_snapshot_list failures with Operation not supported.
- LocalSnapshotManagement logged that Disk '/System/Volumes/Data' did not have the expected snapshot for timestamp 2026-11-25-222410, possibly because it was deleted or reaped by concurrent thinning/purging.
- The logs recorded a failure to mount reference snapshot com.apple.TimeMachine.2026-11-25-222410.local source: Data.
- The terminal command exited with exit_code 0 and is_error false despite the logged backupd errors.

## Concepts
- macOS Time Machine
- tmutil status
- backupd logging
- local APFS snapshots
- snapshot thinning/purging
- reference snapshot mount

_Importance: 4 · Confidence: 1_

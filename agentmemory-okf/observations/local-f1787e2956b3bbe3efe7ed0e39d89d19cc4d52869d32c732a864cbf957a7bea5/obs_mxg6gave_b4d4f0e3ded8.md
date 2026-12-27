---
type: discovery
title: Viewed time-machine-backups skill definition
description: skill_view retrieved macOS Time Machine backup administration guide
resource: agentmemory://observation/obs_mxg6gave_b4d4f0e3ded8
tags: ["Time Machine backups", "macOS sparsebundle", "SMB share administration", "tmutil", "discovery"]
timestamp: 2026-12-09T13:42:04.298886+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

The agent retrieved the time-machine-backups skill, which documents how to diagnose and administer Time Machine backups stored as sparsebundles on SMB shares. The skill emphasizes verifying server-side pool capacity rather than client-reported free space, using tmutil for safe backup deletion, and stopping the owning Mac before moving bundles.

## Facts
- Tool: skill_view with name "time-machine-backups", version 1.0.0, author Hermes Agent, license MIT
- Tags: timemachine, macos, smb, sparsebundle, backups; related skills: samba-mount-access, zfs-storage-admin
- Purpose: diagnose "backup not completed" and "not enough space" errors for Time Machine sparsebundles on SMB shares
- Key diagnostic commands: tmutil destinationinfo, tmutil status, tmutil latestbackup, defaults read com.apple.TimeMachine.plist, log show for backupd process
- Always-on rules include checking server free space via zpool/zfs, sizing 2-3x source data plus 100 GB floor, never hand-deleting inside sparsebundle bands/
- RESULT = 56 indicates BACKUP_FAILED_TARGETVOL_DISK_FULL; insufficient free space after thinning is the canonical floor error

## Concepts
- Time Machine backups
- macOS sparsebundle
- SMB share administration
- tmutil

_Importance: 3 · Confidence: 1_

---
type: discovery
title: Retrieved time-machine-backups skill documentation
description: post_tool_call hook for skill_view of time-machine-backups
resource: agentmemory://observation/obs_mxg5fuoh_784aaa2268e1
tags: ["Time Machine backups", "macOS SMB sparsebundle", "tmutil destination management", "ZFS pool free space monitoring", "backup retention thinning", "discovery"]
timestamp: 2026-12-09T13:13:43.697250+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

The post_tool_call hook returned the complete time-machine-backups skill (v1.0.0) content, a runbook for administering Time Machine backups stored as sparsebundles on SMB shares. It documents diagnostic commands, safety rules around backup deletion and bundle moves, and capacity planning tied to ZFS pool free space rather than client-reported disk space.

## Facts
- Skill name: time-machine-backups, version 1.0.0, author: Hermes Agent, license: MIT
- Tags: timemachine, macos, smb, sparsebundle, backups; related skills: samba-mount-access, zfs-storage-admin
- Runbook diagnoses Time Machine "backup not completed" / "not enough space" on SMB sparsebundle destinations shared across Macs
- Always-on rule: server-side free space (zpool list / zfs list -o avail) matters, not client df, due to Samba quota-derived free space
- Sizing guidance: 2-3x source data per Mac plus Time Machine's 100 GB floor per destination; thinning is forced by free space
- Never hand-delete inside sparsebundle bands/ or mapped/; use tmutil delete -d <dir> -t <date> or remove the whole bundle
- Before moving a bundle, stop the owning Mac and verify idle via smbstatus --locks | grep <bundle>; lock/token files are 0 bytes even during writes
- Procedure A uses tmutil destinationinfo/status/latestbackup/listbackups, defaults read com.apple.TimeMachine.plist, and log show for backupd thinning/free space/failed/cancel messages

## Concepts
- Time Machine backups
- macOS SMB sparsebundle
- tmutil destination management
- ZFS pool free space monitoring
- backup retention thinning

_Importance: 4 · Confidence: 1_

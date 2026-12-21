---
type: FileRead
title: Time Machine backup management reference
description: Loaded macOS Time Machine skill reference for diagnostics and space cleanup
resource: agentmemory://observation/obs_mxg0fjl1_18b8f29cca6d
tags: ["Time Machine backup management", "tmutil delete syntax", "APFS snapshots and purgeable space", "backup thinning", "SMB sparse bundle disk images", "fileread"]
timestamp: 2026-12-09T10:53:31.237171+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

The agent loaded a macOS Time Machine reference explaining how to diagnose insufficient backup space, reconcile APFS purgeable-space reporting with Time Machine accounting, and safely delete old backups to make room. It is relevant because the correct tmutil delete syntax and the 100 GB minimum-free requirement determine whether a new backup can start.

## Facts
- Skill view succeeded for name macos-integrations, file references/time-machine.md.
- Diagnostics: tmutil destinationinfo shows Name, Kind, Mount Point, and ID; tmutil listbackups lists full backup paths and can be counted with wc -l; log show with subsystem com.apple.TimeMachine over the last 24h and grep for full/quota/space/insufficient/fail/thin; diskutil apfs list <diskN> shows Capacity Not Allocated versus Capacity Consumed; tmutil listlocalsnapshots / lists local snapshots; tmutil status shows Running, BackupPhase, and DestinationID.
- APFS purgeable-space discrepancy: df and diskutil report container free space including blocks reclaimable by purging snapshots, while Time Machine accounts for actual free space after all snapshot block references; example shows 570 GB free via df versus 47 GB available to TM, which is not a bug.
- Common error: Insufficient free space after thinning all available backups - free space: X GB, minimum free space: 100 GB, followed by Backup failed: BACKUP_FAILED_NO_SPACE_FOR_LOCAL_SNAPSHOT (50). TM requires 100 GB minimum free, and auto-thinning is conservative, so manual deletion may be needed.
- Correct deletion syntax on macOS Sequoia+: sudo tmutil delete -d "/Volumes/Time Machine" -t "2026-08-14-195246"; -d is the backup disk mount point and -t is the YYYY-MM-DD-HHMMSS timestamp from the backup path.
- Wrong syntax using full backup paths gives error 22, such as sudo tmutil delete "/Volumes/.timemachine/.../2026-08-14-195246.backup/...".
- Thinning keeps hourly for 24h, daily for 1 month, and weekly beyond; when tight, delete oldest monthly/weekly backups first, often 3-month-old backups free the most space per deletion, and check container free space after each batch because each tmutil delete reclaims APFS snapshot blocks.
- Post-cleanup: verify freed space with diskutil apfs list <diskN> Capacity Not Allocated, run sudo tmutil startbackup --auto, and confirm tmutil status progresses through HealthCheckFsck, PreparingSourceVolumes, Copying.
- Network SMB and local destinations can run simultaneously with separate DestinationIDs; SMB uses sparse bundle disk images on the server and requires checking server-side disk space with df -h, while local APFS destinations use native APFS snapshots.

## Concepts
- Time Machine backup management
- tmutil delete syntax
- APFS snapshots and purgeable space
- backup thinning
- SMB sparse bundle disk images

## Files
- `references/time-machine.md`

_Importance: 3 · Confidence: 1_

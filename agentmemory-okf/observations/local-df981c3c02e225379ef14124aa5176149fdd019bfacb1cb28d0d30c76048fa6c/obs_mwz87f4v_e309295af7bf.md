---
type: file_write
title: Add Time Machine reference doc to macos-integrations skill
description: Patched skill index and wrote references/time-machine.md for backup failure diagnosis
resource: agentmemory://observation/obs_mwz87f4v_e309295af7bf
tags: ["Time Machine troubleshooting", "tmutil", "APFS purgeable space", "APFS snapshots", "backup thinning", "diskutil", "macOS file system", "skill documentation", "file_write"]
timestamp: 2026-11-27T16:59:04.159739+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 6
confidence: 1
---
# Summary

Extended the macos-integrations skill with a new Time Machine troubleshooting reference and wired it into the skill's index and routing table. The new document records the diagnostic command sequence, the APFS purgeable/shared-block accounting discrepancy, the 100 GB space requirement, correct tmutil delete syntax, and a manual thinning/backup-restart procedure.

## Facts
- Patched "macos-integrations" skill: added a "Time Machine Backups (references/time-machine.md)" section before the "Computer Use (macOS)" section
- Patched routing table row: "Fix Time Machine backup failures / disk full errors" → time-machine
- New doc covers diagnostic procedure: tmutil destinationinfo, tmutil listbackups, log show with subsystem com.apple.TimeMachine predicate for full|quota|space|insufficient|fail|thin, diskutil apfs list <diskN>, tmutil listlocalsnapshots /, tmutil status
- Explains APFS purgeable-space discrepancy: df/diskutil report container-level free space including blocks reclaimable from snapshots; example 570 GB shown free vs TM reporting 47 GB available
- Error documented: "Insufficient free space after thinning all available backups" and BACKUP_FAILED_NO_SPACE_FOR_LOCAL_SNAPSHOT (50); TM requires 100 GB minimum free to create a new backup
- Correct macOS Sequoia+ deletion syntax: sudo tmutil delete -d "/Volumes/Time Machine" -t "2026-08-14-195246"; full backup paths fail with error 22
- Thinning strategy: TM keeps hourly 24h, daily 1 month, weekly beyond; delete oldest monthly/weekly backups first, ~3-month-old backups free most space; recheck container free space after each batch
- Post-cleanup: verify "Capacity Not Allocated" in diskutil apfs list, then sudo tmutil startbackup --auto, confirm BackupPhase via tmutil status (HealthCheckFsck → PreparingSourceVolumes → Copying)
- Tool call succeeded (status ok, 684 ms); file content truncated in output

## Concepts
- Time Machine troubleshooting
- tmutil
- APFS purgeable space
- APFS snapshots
- backup thinning
- diskutil
- macOS file system
- skill documentation

## Files
- `references/time-machine.md`
- `macos-integrations`

_Importance: 6 · Confidence: 1_

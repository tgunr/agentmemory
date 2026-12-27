---
type: Observation
title: Patch time-machine-backups skill with macOS backup gotchas
description: skill_manage patch adding four Time Machine/SMB operational notes
resource: agentmemory://observation/obs_mxgt4y85_fc732349bb97
tags: ["macOS Time Machine", "TCC / Full Disk Access", "SMB", "rsync", "APFS backup bands", "Info.plist uuid", "zpool / ZFS space", "smbd locks and lsof +L1", "observation"]
timestamp: 2026-12-10T00:17:05.861488+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

The agent patched the time-machine-backups skill, appending four operational gotchas for managing macOS Time Machine backups over network/SMB storage: TCC restrictions on tmutil over SSH, the need to re-check idleness after a copy starts, bundle Info.plist uuid changes on restore, and open-file space reclamation. These persistent notes prevent common retry loops and corrupted/partial backups.

## Facts
- skill_manage patch to skill "time-machine-backups" succeeded: 1 operation applied, no errors, 241ms.
- Added note: SSH `tmutil disable` / `setdestination` fail with "requires Full Disk Access privileges" even as root because of TCC on the remote session, not a permissions bug; `defaults write /Library/Preferences/com.apple.TimeMachine AutoBackup -bool NO` still works to pause (verify with `defaults read`), but `plutil -replace` on that plist fails with "permission denied"; re-pointing the destination must be done in the GUI or via the desktop app's terminal (which holds the GUI session); do not loop on retries.
- Added note: re-check idleness AFTER starting the copy, not just before — an idle Mac's hourly run can start mid-rsync and rewrite bands in the source, yielding a copy that looks complete but mixes old and new bands; monitor the source's newest band mtime and `smbstatus --locks` while copying; if the source changed, keep the original, move the partial copy aside, and re-run rsync after confirming the owning Mac is quiet.
- Added note: a Mac that attaches a bundle rewrites its `Info.plist` uuid; restoring an original bundle over one the Mac already opened breaks the uuid match, so it may create yet another bundle instead of adopting the history; keep the bundle filename and re-point the destination in the GUI after the restore, and verify the uuid in `Info.plist` before trusting the handoff.
- Added note: deleting a bundle the Mac still has open frees no space until the session ends; `rm -rf` returns immediately, `zpool list` stays flat, and `lsof +L1 | grep <pool>` shows `smbd` holding the deleted files; space appears once that Mac disconnects.

## Concepts
- macOS Time Machine
- TCC / Full Disk Access
- SMB
- rsync
- APFS backup bands
- Info.plist uuid
- zpool / ZFS space
- smbd locks and lsof +L1
- skill management patch

_Importance: 5 · Confidence: 1_

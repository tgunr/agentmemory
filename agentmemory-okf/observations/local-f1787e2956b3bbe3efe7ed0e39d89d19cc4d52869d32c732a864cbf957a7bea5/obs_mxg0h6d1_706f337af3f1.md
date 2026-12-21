---
type: file_edit
title: Patched time-machine.md with TM destination state details
description: references/time-machine.md, skill macos-integrations
resource: agentmemory://observation/obs_mxg0h6d1_706f337af3f1
tags: ["Time Machine", "macOS backup thinning", "com.apple.TimeMachine.plist", "disk space troubleshooting", "file_edit"]
timestamp: 2026-12-09T10:54:47.413532+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

The agent expanded the Time Machine troubleshooting section in references/time-machine.md, replacing a short 100 GB free-space note with details about backup thinning behavior, per-destination state reading via defaults, RESULT exit codes, and a caution that BytesAvailable may not match real host free space.

## Facts
- Patched file references/time-machine.md via skill_manage patch operation on skill "macos-integrations"
- Added: TM thinning never deletes the last remaining backup; if current backup set plus 100 GB floor cannot fit, waiting won't help
- Added authoritative command: sudo defaults read /Library/Preferences/com.apple.TimeMachine.plist
- Added RESULT codes table: 0 = success, 50 = BACKUP_FAILED_NO_SPACE_FOR_LOCAL_SNAPSHOT, 56 = BACKUP_FAILED_TARGETVOL_DISK_FULL
- Added warning: BytesAvailable is what TM thinks is available; compare against real host filesystem free space before trusting it
- Tool result: success true, 1 operation applied

## Concepts
- Time Machine
- macOS backup thinning
- com.apple.TimeMachine.plist
- disk space troubleshooting

## Files
- `references/time-machine.md`

_Importance: 5 · Confidence: 1_

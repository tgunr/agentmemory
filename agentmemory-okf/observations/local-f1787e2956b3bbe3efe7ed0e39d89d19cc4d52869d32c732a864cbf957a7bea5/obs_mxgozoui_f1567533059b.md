---
type: CommandRun
title: Time Machine status and destination check on macOS
description: Diagnosed backup state via tmutil, plist, and backupd logs; ~52s runtime, exit code 0
resource: agentmemory://observation/obs_mxgozoui_f1567533059b
tags: ["Time Machine", "tmutil", "backupd", "macOS backup diagnostics", "SMB network destination", "backup thinning / free space", "commandrun"]
timestamp: 2026-12-09T22:21:01.962456+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

A diagnostic check of Time Machine on macOS revealed no active backup and that the local disk was the most recent destination. The plist contained a RESULT=56 failure entry alongside RESULT=0 successes, and backupd logs showed repeated client connection cancellations, suggesting interrupted or cancelled backups. This output helps determine whether backup failures or aborts are the cause of missing or stale backups.

## Facts
- tmutil status showed Running = 0 and Percent = -1, so no backup was in progress at check time.
- Two destinations configured: network "TimeMachine" at smb://davec@SAMBA._smb._tcp.local./TimeMachine (ID 013BC2A8-691C-47A6-B530-B38A927B7F0E) and local "Time Machine" at /Volumes/Time Machine (ID 1A401E2F-7C6B-4593-8AC7-0632E4708059).
- LastDestinationID was the local volume 1A401E2F-7C6B-4593-8AC7-0632E4708059.
- com.apple.TimeMachine.plist contained RESULT = 56 with BytesAvailable = 94757658624 and BytesUsed = 1629121470464, plus another RESULT = 0 with BytesAvailable = 1059321675776 and BytesUsed = 2940944379904, indicating at least one failed backup result alongside a successful one.
- backupd logs for the last 3h showed repeated XPC "connection invalidated because the client process ... either cancelled the connection or exited" messages (pids 2545, 84481, 963, 81328) between 16:17 and 16:21 on 2026-12-09.
- The terminal command completed with exit code 0 in ~51882 ms and no error.

## Concepts
- Time Machine
- tmutil
- backupd
- macOS backup diagnostics
- SMB network destination
- backup thinning / free space

## Files
- `/Library/Preferences/com.apple.TimeMachine.plist`

_Importance: 4 · Confidence: 1_

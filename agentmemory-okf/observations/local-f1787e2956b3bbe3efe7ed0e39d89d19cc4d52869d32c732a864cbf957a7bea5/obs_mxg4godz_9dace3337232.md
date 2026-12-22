---
type: CommandRun
title: SMB mount test with unmount failure
description: Terminal command testing mount_smbfs on Time Machine share
resource: agentmemory://observation/obs_mxg4godz_9dace3337232
tags: ["mount_smbfs", "SMB mount", "diskutil unmount", "Time Machine backup", "commandrun"]
timestamp: 2026-12-09T12:46:22.583232+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A terminal command tested SMB connectivity by mounting a Time Machine backup share at /tmp/tm2test, then performed write and mkdir tests which both succeeded. The final diskutil unmount failed, causing the overall command to exit with code 1 after 45 seconds despite the mount and filesystem operations working correctly.

## Facts
- Command mounted SMB share //davec@10.1.2.1/TimeMachine2 to /tmp/tm2test using mount_smbfs -N
- Write test succeeded: WRITE_OK
- Directory creation test succeeded: MKDIR_OK
- diskutil unmount failed: "Unmount failed for /tmp/tm2test"
- Exit code: 1, status: error, duration: 45024ms
- Command was flagged for delete in root path and auto-approved by smart approval

## Concepts
- mount_smbfs
- SMB mount
- diskutil unmount
- Time Machine backup

## Files
- `/tmp/tm2test`

_Importance: 5 · Confidence: 1_

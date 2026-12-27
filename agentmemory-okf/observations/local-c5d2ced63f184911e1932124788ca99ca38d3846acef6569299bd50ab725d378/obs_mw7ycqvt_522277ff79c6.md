---
type: CommandRun
title: Cleanup Hermes test directories locally and via SSH
description: Terminal command removed local dir and cleaned remote server test dirs
resource: agentmemory://observation/obs_mw7ycqvt_522277ff79c6
tags: ["directory cleanup", "rm -rf", "remote SSH command execution", "test artifact removal", "commandrun"]
timestamp: 2026-11-08T14:53:29.745284+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

A terminal command cleaned up Hermes test directories both locally on /Volumes/design and remotely on root@10.1.2.1 under /beta/design. The local .hermes-ghosttest directory was removed successfully; the corresponding remote path was already absent. Several other test directories were deleted on the server, leaving only .hermes-guishtest behind.

## Facts
- Local directory /Volumes/design/.hermes-ghosttest contained only . and .DS_Store; removed with rm -rf, exit code 0
- Remote server root@10.1.2.1: /beta/design/.hermes-ghosttest did not exist
- Remote cleanup removed /beta/design/.hermes-streamtest, /beta/design/.hermes-vetotest, /beta/design/.hidtest-file, /beta/design/.hidtest-dir
- Remaining Hermes/HID test artifact on server: .hermes-guishtest
- Command was flagged for deletion in root path and auto-approved by smart approval

## Concepts
- directory cleanup
- rm -rf
- remote SSH command execution
- test artifact removal

## Files
- `/Volumes/design/.hermes-ghosttest`
- `/beta/design`

_Importance: 5 · Confidence: 1_

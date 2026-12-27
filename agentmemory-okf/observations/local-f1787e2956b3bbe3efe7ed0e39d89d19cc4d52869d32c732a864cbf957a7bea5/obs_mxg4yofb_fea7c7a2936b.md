---
type: CommandRun
title: Enable macOS Time Machine AutoBackup via SSH
description: Remote defaults write on imacm1.local
resource: agentmemory://observation/obs_mxg4yofb_fea7c7a2936b
tags: ["macOS defaults", "TimeMachine AutoBackup", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-09T13:00:22.439532+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A remote SSH command enabled Time Machine automatic backups on imacm1.local by writing the AutoBackup preference to YES via macOS defaults. The command exited cleanly (exit=0) and reading the preference back confirmed the value is 1 (true). This is a system-level configuration change executed without interactive password prompts.

## Facts
- SSH command ran on imacm1.local with BatchMode=yes and ConnectTimeout=15
- Command: sudo -n defaults write /Library/Preferences/com.apple.TimeMachine AutoBackup -bool YES
- Write succeeded with exit=0; readback returned AutoBackup = 1
- Terminal tool completed in 834ms with no error

## Concepts
- macOS defaults
- TimeMachine AutoBackup
- SSH remote command execution

## Files
- `/Library/Preferences/com.apple.TimeMachine`

_Importance: 5 · Confidence: 1_

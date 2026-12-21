---
type: CommandRun
title: Time Machine status check via SSH on pro.local
description: SSH command executed to inspect tmutil and AutoBackup settings
resource: agentmemory://observation/obs_mxg47p7h_39e5de5d55f2
tags: ["Time Machine", "tmutil", "SSH remote command execution", "macOS AutoBackup", "commandrun"]
timestamp: 2026-12-09T12:39:23.741477+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

An SSH command was run against pro.local to query Time Machine configuration and status. The check confirmed AutoBackup is enabled (defaults value 1) but no backup is currently running (Running=0). Attempts to disable Time Machine via tmutil failed due to missing root privileges, and tmutil isautomatic is not supported on this system.

## Facts
- Command: ssh -o BatchMode=yes -o ConnectTimeout=8 pro.local 'tmutil disable; tmutil isautomatic 2>&1 || defaults read /Library/Preferences/com.apple.TimeMachine AutoBackup 2>&1; tmutil status | head -6'
- Exit code: 0, duration: 27690ms (~27.7s)
- tmutil disable failed: requires root privileges
- tmutil isautomatic: Unrecognized verb
- defaults read com.apple.TimeMachine AutoBackup returned 1 (AutoBackup enabled)
- tmutil status shows Running=0, Percent=-1, ClientID=com.apple.backupd (backup not running)

## Concepts
- Time Machine
- tmutil
- SSH remote command execution
- macOS AutoBackup

_Importance: 4 · Confidence: 1_

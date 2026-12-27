---
type: CommandRun
title: SSH tmutil disable check on pro.local requires Full Disk Access
description: Remote macOS Time Machine status probe via SSH
resource: agentmemory://observation/obs_mxg48hw1_189aca0bab61
tags: ["tmutil", "Time Machine", "Full Disk Access", "macOS Security & Privacy", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-09T12:40:00.913324+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

A remote probe over SSH attempted to disable Time Machine and read its AutoBackup setting on pro.local. The tmutil disable operation was blocked because Terminal lacks Full Disk Access in macOS Security & Privacy, exiting with code 80. The AutoBackup default nonetheless read as 1, indicating Time Machine automatic backups are currently enabled.

## Facts
- Executed ssh to pro.local with BatchMode=yes and ConnectTimeout=8
- Command attempted sudo -n tmutil disable then read AutoBackup defaults
- tmutil disable failed with disable_exit=80 due to missing Full Disk Access for Terminal
- defaults read /Library/Preferences/com.apple.TimeMachine AutoBackup returned 1
- Overall SSH exit code was 0, command completed without shell error

## Concepts
- tmutil
- Time Machine
- Full Disk Access
- macOS Security & Privacy
- SSH remote command execution

_Importance: 4 · Confidence: 1_

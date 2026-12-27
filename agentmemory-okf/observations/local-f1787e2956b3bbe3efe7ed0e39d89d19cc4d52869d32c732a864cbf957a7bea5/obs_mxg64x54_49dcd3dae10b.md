---
type: CommandRun
title: Disabled TimeMachine AutoBackup on imacm1.local
description: Remote macOS preference update via SSH
resource: agentmemory://observation/obs_mxg64x54_49dcd3dae10b
tags: ["TimeMachine", "macOS defaults", "SSH remote administration", "commandrun"]
timestamp: 2026-12-09T13:33:13.288178+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A remote SSH command successfully disabled TimeMachine automatic backups on imacm1.local by setting AutoBackup to false. The setting was verified immediately after writing it.

## Facts
- Command ran: ssh imacm1.local 'sudo -n defaults write /Library/Preferences/com.apple.TimeMachine AutoBackup -bool NO'
- Command exit code was 0 and sudo command exit code was 0
- Verification read /Library/Preferences/com.apple.TimeMachine AutoBackup returned 0, indicating AutoBackup is disabled

## Concepts
- TimeMachine
- macOS defaults
- SSH remote administration

_Importance: 5 · Confidence: 1_

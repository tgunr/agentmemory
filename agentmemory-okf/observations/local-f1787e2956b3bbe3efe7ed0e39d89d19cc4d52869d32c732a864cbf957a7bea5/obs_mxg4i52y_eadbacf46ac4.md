---
type: CommandRun
title: Disable Time Machine AutoBackup via SSH on two Macs
description: Ran sudo defaults write on pro.local and imacm1.local
resource: agentmemory://observation/obs_mxg4i52y_eadbacf46ac4
tags: ["macOS defaults", "Time Machine", "SSH remote command execution", "SMB network mount", "commandrun"]
timestamp: 2026-12-09T12:47:30.874742+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A shell script iterated over two local macOS hosts to disable Time Machine AutoBackup using sudo defaults write. pro.local could not write the preference domain (exit 1), while imacm1.local succeeded (exit 0, value read back as 0). pro.local also showed an active TimeMachine SMB network mount. The task completed with an overall error status due to the failure on pro.local.

## Facts
- Command targeted hosts pro.local and imacm1.local with 15s SSH connect timeout
- pro.local failed to write /Library/Preferences/com.apple.TimeMachine AutoBackup; defaults_exit=1
- imacm1.local successfully set AutoBackup to 0; defaults_exit=0
- pro.local has TimeMachine SMB mount at /Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-9925-4D2E-99B1-DE19A04D2A98/timemachine
- Overall command exit code was 1 with status error and duration 44818ms

## Concepts
- macOS defaults
- Time Machine
- SSH remote command execution
- SMB network mount

_Importance: 5 · Confidence: 1_

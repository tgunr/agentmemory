---
type: CommandRun
title: tmutil setdestination failed: requires root privileges
description: SSH to pro.local attempted to add SMB Time Machine destination smb://davec@10.1.2.1/TimeMachine2
resource: agentmemory://observation/obs_mxg4ttyt_3e1e08356c53
tags: ["Time Machine", "tmutil", "SMB", "root privileges", "SSH", "commandrun"]
timestamp: 2026-12-09T12:56:36.341649+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command to pro.local attempted to add a Time Machine backup destination over SMB using tmutil setdestination, but the operation was rejected because it requires root privileges. The command then listed the current destination info, showing one existing network Time Machine volume named timemachine. No system changes were made.

## Facts
- Command ran via SSH to pro.local with BatchMode=yes and 15s connect timeout
- tmutil setdestination returned: "tmutil: setdestination requires root privileges."
- Shell exit code was 0 despite tmutil failure
- Existing destination: Name=timemachine, Kind=Network, URL=smb://davec@SAMBA._smb._tcp.local./timemachine, ID=FAECB0D4-63FF-4006-A098-111EF90A069E
- Command duration was 556 ms, no tool error

## Concepts
- Time Machine
- tmutil
- SMB
- root privileges
- SSH

## Files
- `none`

_Importance: 5 · Confidence: 1_

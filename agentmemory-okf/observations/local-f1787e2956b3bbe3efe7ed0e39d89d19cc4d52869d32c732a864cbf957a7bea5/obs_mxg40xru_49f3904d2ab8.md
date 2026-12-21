---
type: CommandRun
title: Time Machine backup status checked via SSH on local hosts
description: Diagnostic SSH command over pro.local and imacm1.local
resource: agentmemory://observation/obs_mxg40xru_49f3904d2ab8
tags: ["Time Machine", "tmutil", "SSH", "network backup destination", "SMB", "commandrun"]
timestamp: 2026-12-09T12:34:08.250063+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

A diagnostic SSH command checked Time Machine backup status on two local Mac hosts. pro.local responded successfully, showing user davec, an idle backup session, and a SMB network Time Machine destination; imacm1.local did not respond due to an SSH port 22 connection timeout.

## Facts
- Terminal command ran for 63892ms, exit code 0, no error
- Iterated hosts pro.local and imacm1.local using SSH BatchMode with 6s connect timeout
- pro.local reachable as user "davec"; Time Machine session not running (Running = 0, Percent = -1)
- pro.local Time Machine destination: network "timemachine" at smb://davec@SAMBA._smb._tcp.local./timemachine, ID FAECB0D4-63FF-4006-A098-111EF90A069E
- imacm1.local unreachable: SSH connect to port 22 timed out

## Concepts
- Time Machine
- tmutil
- SSH
- network backup destination
- SMB

_Importance: 4 · Confidence: 1_

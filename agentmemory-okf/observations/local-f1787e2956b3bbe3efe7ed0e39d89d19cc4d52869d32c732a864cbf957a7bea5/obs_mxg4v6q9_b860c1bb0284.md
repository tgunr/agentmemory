---
type: CommandRun
title: tmutil setdestination failed due to Full Disk Access on pro.local
description: SSH command to configure Time Machine backup destination via SMB
resource: agentmemory://observation/obs_mxg4v6q9_b860c1bb0284
tags: ["tmutil", "Time Machine", "Full Disk Access", "macOS", "SMB", "backup destination", "commandrun"]
timestamp: 2026-12-09T12:57:39.537692+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command attempted to add a new Time Machine backup destination at smb://davec@10.1.2.1/TimeMachine2 on pro.local using tmutil setdestination with sudo -n. The operation failed because tmutil requires Full Disk Access privileges for Terminal. A subsequent tmutil destinationinfo showed an existing network backup destination named "timemachine" pointing to an SMB share via mDNS. The command completed with exit code 0 despite the tmutil failure.

## Facts
- Ran ssh -o BatchMode=yes -o ConnectTimeout=15 pro.local with sudo -n tmutil setdestination -a "smb://davec@10.1.2.1/TimeMachine2"
- tmutil setdestination requires Full Disk Access privileges in Security & Privacy preference pane
- Existing destination info: Name: timemachine, Kind: Network, URL: smb://davec@SAMBA._smb._tcp.local./timemachine, ID: FAECB0D4-63FF-4006-A098-111EF90A069E
- Command was flagged for sudo with privilege flag and auto-approved by smart approval
- Exit code 0, duration 48809ms, no tool error

## Concepts
- tmutil
- Time Machine
- Full Disk Access
- macOS
- SMB
- backup destination

## Files
- `pro.local`

_Importance: 5 · Confidence: 1_

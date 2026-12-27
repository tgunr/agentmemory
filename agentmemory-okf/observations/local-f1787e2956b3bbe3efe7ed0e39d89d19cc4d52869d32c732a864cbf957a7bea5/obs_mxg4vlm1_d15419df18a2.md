---
type: CommandRun
title: tmutil setdestination failed due to Full Disk Access
description: SSH to pro.local attempted to add SMB Time Machine destination
resource: agentmemory://observation/obs_mxg4vlm1_d15419df18a2
tags: ["tmutil Time Machine", "Full Disk Access macOS", "SMB backup destination", "セキュリティとプライバシー フルディスクアクセス", "commandrun"]
timestamp: 2026-12-09T12:57:58.825579+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command to pro.local attempted to add an SMB Time Machine destination using tmutil setdestination, but the operation was blocked because Terminal lacks Full Disk Access privileges in macOS Security & Privacy. Despite the failure, destinationinfo revealed an existing network Time Machine destination at smb://davec@SAMBA._smb._tcp.local./timemachine. The command was auto-approved and exited with code 0.

## Facts
- Command ran via SSH to pro.local with BatchMode and 15s ConnectTimeout
- tmutil setdestination failed: requires Full Disk Access privileges for Terminal
- Error instructs to add Terminal to Full Disk Access in Security & Privacy preference pane
- Existing destination info shows: Name=timemachine, Kind=Network, URL=smb://davec@SAMBA._smb._tcp.local./timemachine, ID=FAECB0D4-63FF-4006-A098-111EF90A069E
- Command exit code was 0; auto-approved by smart approval despite sudo/privilege flags
- Duration was 9705ms, no error_message

## Concepts
- tmutil Time Machine
- Full Disk Access macOS
- SMB backup destination
- セキュリティとプライバシー フルディスクアクセス

_Importance: 5 · Confidence: 1_

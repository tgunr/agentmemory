---
type: CommandRun
title: Time Machine backup listing via SSH on pro.local and imacm1.local
description: tmutil listbackups -d requires a mount point argument
resource: agentmemory://observation/obs_mxg5torp_7f4ad6f4a5cd
tags: ["Time Machine", "tmutil listbackups", "macOS backup enumeration", "SSH remote command", "commandrun"]
timestamp: 2026-12-09T13:24:29.221322+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

Attempted to enumerate Time Machine backups on two remote Macs. The -d flag was invoked without the required mount_point argument, so tmutil only printed usage; no backups were listed. Need to supply the backup destination mount point (or omit -d) to retrieve actual backup counts.

## Facts
- SSH'd to pro.local and imacm1.local running tmutil listbackups -d without a mount point
- Both hosts printed "Usage: tmutil listbackups [-m] [-t] [-d mount_point]"
- Backup count returned 0 on both hosts (command produced no backup list)
- Command completed with exit_code 0 after ~108s

## Concepts
- Time Machine
- tmutil listbackups
- macOS backup enumeration
- SSH remote command

_Importance: 4 · Confidence: 1_

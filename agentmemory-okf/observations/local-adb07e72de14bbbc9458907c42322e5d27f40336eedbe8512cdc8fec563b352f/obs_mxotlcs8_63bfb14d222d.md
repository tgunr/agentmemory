---
type: CommandRun
title: List PHP session files via SSH
description: Inspecting session storage on remote host 10.1.2.1
resource: agentmemory://observation/obs_mxotlcs8_63bfb14d222d
tags: ["PHP sessions", "session storage", "SSH remote execution", "Linux file permissions", "commandrun"]
timestamp: 2026-12-15T14:52:00.632176+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 3
confidence: 1
---
# Summary

The user executed an SSH command to list and count PHP session files in the remote system's session directory. This was done to assess the state or volume of active user sessions.

## Facts
- The directory /var/lib/php/sessions contains 37 session files.
- Session files follow the pattern 'sess_[id]' and are owned by www-data.
- Several session files have a size of 0 bytes, indicating empty or expired sessions.

## Concepts
- PHP sessions
- session storage
- SSH remote execution
- Linux file permissions

## Files
- `/var/lib/php/sessions`

_Importance: 3 · Confidence: 1_

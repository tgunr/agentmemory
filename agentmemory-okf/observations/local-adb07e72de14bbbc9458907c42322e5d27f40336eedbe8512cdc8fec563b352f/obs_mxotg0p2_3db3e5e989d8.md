---
type: Error
title: Terminal command timeout
description: SSH grep command for password_hash exceeded 120s limit
resource: agentmemory://observation/obs_mxotg0p2_3db3e5e989d8
tags: ["command timeout", "remote file search", "SSH grep", "error"]
timestamp: 2026-12-15T14:47:51.686609+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 3
confidence: 1
---
# Summary

An attempt to search for password_hash across several directories via SSH timed out. The grep operation on the remote filesystem is taking longer than the allocated 120s window.

## Facts
- Command: ssh -o ConnectTimeout=8 root@10.1.2.1 'grep -rl \"password_hash\" /alpha /tmp /root /backup 2>/dev/null | grep -v \"^/proc\" | head -20'
- Exit code 124 indicates a timeout
- Timeout limit was set to 120 seconds

## Concepts
- command timeout
- remote file search
- SSH grep

## Files
- `/alpha`
- `/tmp`
- `/root`
- `/backup`

_Importance: 3 · Confidence: 1_

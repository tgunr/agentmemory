---
type: CommandRun
title: Plex Media Server process and log inspection
description: Ran ps, ls, find, and lsof to check PMS PID 177043 and its log directory
resource: agentmemory://observation/obs_mxyu8728_3c18e7f20aea
tags: ["process monitoring", "log file inspection", "Plex Media Server", "sudo privilege escalation", "lsof", "commandrun"]
timestamp: 2026-12-22T15:07:28.064389+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Inspected the running Plex Media Server process (PID 177043) and its log directory on 2026-12-22. Verified the process is running, listed recent log files including Transcoder Statistics and Crash Uploader logs, and checked for open log file handles via lsof, which returned none. The terminal command used sudo and was auto-approved despite a privilege escalation flag.

## Facts
- Plex Media Server process PID 177043 started at Tue Dec 22 08:05:23 2026
- Command path: /usr/lib/plexmediaserver/Plex Media Server
- Logs directory: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/
- Log files include Plex Crash Uploader logs, Plex Transcoder Statistics logs, and Plex DLNA Server Neptune.log
- lsof -p 177043 returned no open log files
- Command was flagged for sudo privilege escalation and auto-approved
- Tool duration: 1872ms, exit code 0, no error

## Concepts
- process monitoring
- log file inspection
- Plex Media Server
- sudo privilege escalation
- lsof

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/`
- `/usr/lib/plexmediaserver/Plex Media Server`

_Importance: 5 · Confidence: 1_

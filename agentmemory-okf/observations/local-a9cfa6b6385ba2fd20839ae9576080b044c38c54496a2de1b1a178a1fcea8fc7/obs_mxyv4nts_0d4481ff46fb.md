---
type: CommandRun
title: Plex activity monitoring command interrupted
description: Terminal command polling Plex activities API exited with code 130
resource: agentmemory://observation/obs_mxyv4nts_0d4481ff46fb
tags: ["Plex Media Server metadata scanning", "API polling with authentication token", "shell command monitoring", "commandrun"]
timestamp: 2026-12-22T15:32:42.784520+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A shell command was executed to monitor Plex Media Server metadata update activity by polling the /activities endpoint with an authentication token extracted from Preferences.xml. The command successfully captured multiple metadata update events for various music artists before being interrupted, resulting in exit code 130 and an error status. The observation captures Plex library scanning behavior in progress.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep and cut
- Polled http://127.0.0.1:32400/activities?X-Plex-Token=$TOK every 30 seconds for up to 16 iterations
- Command ran for 210805 ms (~3.5 minutes) before being interrupted
- Exit code 130 indicates the process was interrupted by a signal (SIGINT)
- Output showed "Updating Metadata" titles for multiple music artists and albums across timestamped log entries
- task_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
- Timestamp: 2026-12-22T15:32:42.784520+00:00

## Concepts
- Plex Media Server metadata scanning
- API polling with authentication token
- shell command monitoring

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_

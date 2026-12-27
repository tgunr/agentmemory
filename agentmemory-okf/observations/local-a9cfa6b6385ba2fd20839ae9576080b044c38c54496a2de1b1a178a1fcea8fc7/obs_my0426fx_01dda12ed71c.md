---
type: CommandRun
title: Queried Plex Media Server SQLite library database for album metadata
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_my0426fx_01dda12ed71c
tags: ["SQLite database query", "Plex Media Server library database", "terminal command", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-23T12:30:29.661142+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite inspection of the Plex Media Server library database was performed to enumerate albums and track counts under two parent IDs (30500 and 30433), revealing John Lennon albums and potential duplicate entries across different IDs. The command executed successfully but triggered a sudo privilege escalation warning that was auto-approved.

## Facts
- Tool: terminal; command used sudo sqlite3 -readonly -header -column against Plex library DB
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- First query: albums under parent_id=30500 joined with artist metadata (Lennon, John), track counts included
- Second query: albums under parent_id=30433 with track counts only, output limited to 25 rows via head -25
- Query results show John Lennon albums with track counts; duplicate album titles appear with different IDs (e.g., Anthology: Ascot [CD1] at IDs 30434 and 42355)
- Exit code 0, status ok, duration 1933 ms, no error message
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- SQLite database query
- Plex Media Server library database
- terminal command
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_

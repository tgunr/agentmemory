---
type: CommandRun
title: Plex library sections queried via local API
description: post_tool_call hook output from terminal command
resource: agentmemory://observation/obs_mxysu28f_b2148a94655f
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "Plex library sections", "shell command execution", "commandrun"]
timestamp: 2026-12-22T14:28:29.007516+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command retrieved the Plex authentication token from the server's Preferences.xml file, then called the Plex Media Server local API to enumerate all library sections. The result shows the server's media library structure including sections for movies, TV shows, music, audiobooks, photos, and videos, each with their assigned agent and scanner. The command executed successfully without errors and was auto-approved due to a prior saved approval for flagged script execution.

## Facts
- Command extracted PlexOnlineToken (20 chars) from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Queried http://127.0.0.1:32400/library/sections?X-Plex-Token=$TOK and parsed Directory XML
- Returned 8 library sections: Movies (key 2), TV Shows (1), Audiobooks (5), Music (6), Radio (11), Photos (7), Home Videos (4), Other Videos (3)
- Command duration 424ms, exit code 0, no error
- Command was flagged for script execution via -c flag and auto-approved by saved 'always' approval

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- Plex library sections
- shell command execution

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_

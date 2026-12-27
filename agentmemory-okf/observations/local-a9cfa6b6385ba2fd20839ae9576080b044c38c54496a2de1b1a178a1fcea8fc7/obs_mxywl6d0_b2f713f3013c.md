---
type: CommandRun
title: Plex SQLite metadata query via terminal
description: Extracted Plex token and queried library database for Rockin Jukebox tracks
resource: agentmemory://observation/obs_mxywl6d0_b2f713f3013c
tags: ["Plex Media Server", "SQLite database", "metadata_items table", "PlexOnlineToken", "Linux terminal", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T16:13:32.916663+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted the PlexOnlineToken from the Plex Media Server Preferences.xml file and then ran several read-only SQL queries against the library database to find tracks with "Rockin Jukebox" in their file path. The results showed 118 tracks by Various Artists across 2 albums, primarily on "Almost have it all". The command was flagged for sudo privilege escalation but auto-approved by smart approval.

## Facts
- Terminal command ran for 2786ms with exit code 0 and no error
- PlexOnlineToken extracted from Preferences.xml using sudo grep/cut
- Queries run against com.plexapp.plugins.library.db SQLite database in read-only mode
- SQL filtered media_parts.file LIKE '%Rockin Jukebox%' across metadata_items joins
- Results: 118 titles under Various Artists, 2 distinct albums
- Sample tracks all on album "Almost have it all" by Various Artists
- One artist returned: Various Artists (ID 47816) with poster URL
- Command was flagged for sudo combined-flag privilege escalation and auto-approved

## Concepts
- Plex Media Server
- SQLite database
- metadata_items table
- PlexOnlineToken
- Linux terminal
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_

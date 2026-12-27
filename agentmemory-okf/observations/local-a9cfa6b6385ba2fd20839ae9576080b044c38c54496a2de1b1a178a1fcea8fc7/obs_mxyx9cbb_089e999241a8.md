---
type: CommandRun
title: Plex Media Server metadata and poster count query
description: Terminal command extracting Plex token and querying metadata items
resource: agentmemory://observation/obs_mxyx9cbb_089e999241a8
tags: ["Plex Media Server API", "Plex Preferences.xml token extraction", "Plex library database SQLite query", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T16:32:20.375598+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect Plex Media Server metadata. It extracted the Plex authentication token from Preferences.xml, queried six library metadata IDs via the local Plex API to confirm parent/child relationships under collection 2260018, and counted poster-backed metadata items in the Plex SQLite database, finding 118 items both with and without the user_thumb_url filter.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Queried http://127.0.0.1:32400/library/metadata/$id for IDs 2260089, 2260119, 2260229, 2260090, 2260120, 2260240 with X-Plex-Token header
- First three metadata items (2260089, 2260119, 2260229) have parentRatingKey 2260018; last three have parentRatingKey pointing to the first three respectively
- SQLite query on com.plexapp.plugins.library.db returned 118 metadata_items with metadata_type=9 under parent_id 2260018 with user_thumb_url IS NOT NULL, and 118 total metadata_type=9 items under parent_id 2260018
- Command duration was 1433 ms, exit code 0, status ok
- Command was flagged for sudo with combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- Plex Media Server API
- Plex Preferences.xml token extraction
- Plex library database SQLite query
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_

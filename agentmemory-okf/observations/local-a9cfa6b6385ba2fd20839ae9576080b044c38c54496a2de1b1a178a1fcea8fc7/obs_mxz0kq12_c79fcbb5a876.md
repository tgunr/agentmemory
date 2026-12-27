---
type: CommandRun
title: Query Plex Media Server for album metadata
description: Extracted Plex token and fetched metadata for 5 library items via curl
resource: agentmemory://observation/obs_mxz0kq12_c79fcbb5a876
tags: ["Plex Media Server API", "PlexOnlineToken", "library metadata query", "curl API request", "XML parsing", "commandrun"]
timestamp: 2026-12-22T18:05:10.214547+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command extracted the Plex authentication token from the server preferences file and used it to query the Plex Media Server API for metadata on 5 specific library items. The command parsed XML responses to extract titles, leaf counts, and parent titles, revealing that most items belonged to the "Three Dog Night" collection while one belonged to "Tommy T".

## Facts
- Terminal command completed in 1394ms with exit code 0
- PlexOnlineToken extracted via sudo grep from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Queried Plex API at http://127.0.0.1:32400/library/metadata/ for ratingKeys 2595, 3153, 7102, 43140, 2260376
- Results: 4 items with parentTitle "Three Dog Night" and 1 item "Videos" with parentTitle "Tommy T" and leafCount 26
- Command parsed XML to extract title, leafCount, and parentTitle for type="album" entries

## Concepts
- Plex Media Server API
- PlexOnlineToken
- library metadata query
- curl API request
- XML parsing

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_

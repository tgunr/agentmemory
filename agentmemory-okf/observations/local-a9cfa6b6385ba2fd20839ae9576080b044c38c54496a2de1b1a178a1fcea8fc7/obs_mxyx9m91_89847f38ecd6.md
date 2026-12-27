---
type: CommandRun
title: Plex album thumbnail batch download via terminal
description: Extracted Plex token, queried library DB for 118 albums, downloaded thumbnails, verified all HTTP 200 responses
resource: agentmemory://observation/obs_mxyx9m91_89847f38ecd6
tags: ["Plex Media Server API", "SQLite database query", "batch file download", "sudo privilege escalation", "PlexOnlineToken authentication", "commandrun"]
timestamp: 2026-12-22T16:32:33.253683+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to batch-download Plex Media Server album thumbnails. It extracted the authentication token from Preferences.xml, queried the library SQLite database for 118 album metadata entries, then downloaded each thumbnail via the Plex local API. All requests succeeded with HTTP 200, and file sizes ranged from approximately 120KB to 433KB, confirming successful bulk thumbnail retrieval.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Queried com.plexapp.plugins.library.db SQLite database for metadata_items where metadata_type=9 and parent_id=2260018
- 118 album records retrieved and written to /tmp/rj_album_ids.txt
- Downloaded thumbnails via http://127.0.0.1:32400/library/metadata/$id/thumb?X-Plex-Token=$TOK for each album
- All 118 thumbnail requests returned HTTP 200 status code
- Downloaded file sizes ranged from 120026 bytes to 432784 bytes
- Command was flagged for sudo combined-flag privilege escalation and auto-approved
- Command duration was 4087 ms, exit code 0, no errors

## Concepts
- Plex Media Server API
- SQLite database query
- batch file download
- sudo privilege escalation
- PlexOnlineToken authentication

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/tmp/rj_album_ids.txt`
- `/tmp/rj_album_thumb_status.txt`

_Importance: 5 · Confidence: 1_

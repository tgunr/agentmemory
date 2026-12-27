---
type: CommandRun
title: Plex DELETE metadata request returned 400 Bad Request
description: terminal tool call attempting to remove library item 2259876 via Plex API
resource: agentmemory://observation/obs_mxywqdgr_2d40fc59ea97
tags: ["Plex Media Server API", "HTTP DELETE library metadata", "PlexOnlineToken authentication", "commandrun"]
timestamp: 2026-12-22T16:17:35.403445+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

The agent ran a shell command to authenticate to the local Plex Media Server using a token scraped from Preferences.xml, then attempted to DELETE library metadata item 2259876. The server responded with HTTP 400 Bad Request, and a subsequent GET verified the album "Almost have it all" remains in the Music library, so the deletion did not succeed.

## Facts
- Tool: terminal, command extracted PlexOnlineToken from Preferences.xml then sent DELETE to http://127.0.0.1:32400/library/metadata/2259876?X-Plex-Token=$TOK
- DELETE response: 400 Bad Request HTML, indicating the removal failed
- Follow-up GET confirmed item 2259876 still exists: album "Almost have it all", ratingKey 2259876, librarySectionID 6 (Music)
- Command duration 328ms, tool status ok, exit_code 0, no tool-level error
- Token source path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml

## Concepts
- Plex Media Server API
- HTTP DELETE library metadata
- PlexOnlineToken authentication

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_

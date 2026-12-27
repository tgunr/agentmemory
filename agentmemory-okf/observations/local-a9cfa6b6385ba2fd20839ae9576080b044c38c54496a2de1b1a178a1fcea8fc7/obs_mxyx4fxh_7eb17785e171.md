---
type: CommandRun
title: Plex album thumbnail fetch and metadata query
description: post_tool_call hook output for terminal command inspecting Plex Media Server
resource: agentmemory://observation/obs_mxyx4fxh_7eb17785e171
tags: ["Plex Media Server", "Plex API", "X-Plex-Token authentication", "SQLite database query", "HTTP thumbnail retrieval", "commandrun"]
timestamp: 2026-12-22T16:28:31.781039+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command inspected Plex Media Server by extracting an auth token from Preferences.xml, fetching thumbnails for three album IDs, querying the library SQLite database, and searching for a Maria track. Only album 2260229 ("Leave One Light On") had a valid thumbnail and complete metadata; the other two albums returned 404s and empty database fields. The single child track found was 2260230, also titled "Leave One Light On".

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Fetched thumbs for album IDs 2260229, 2260090, 2260120 via http://127.0.0.1:32400/library/metadata/$id/thumb?X-Plex-Token=$TOK
- Album 2260229 thumb returned HTTP 200 image/jpeg 388349 bytes; albums 2260090 and 2260120 returned HTTP 404
- SQLite query on com.plexapp.plugins.library.db showed 2260229 "Leave One Light On" (2026) with user_thumb_url metadata://posters/c84134486c0795719229064f85d8b960739cbc4c and originally_available_at 1796947200
- Albums 2260090 "A life of love" and 2260120 "Almost have it all" had empty year, user_thumb_url, and originally_available_at fields
- Child track of 2260229: track 2260230 "Leave One Light On"
- Maria track search returned no visible track results
- Command duration 2063ms, exit_code 0; auto-approved despite sudo privilege escalation flag

## Concepts
- Plex Media Server
- Plex API
- X-Plex-Token authentication
- SQLite database query
- HTTP thumbnail retrieval

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_

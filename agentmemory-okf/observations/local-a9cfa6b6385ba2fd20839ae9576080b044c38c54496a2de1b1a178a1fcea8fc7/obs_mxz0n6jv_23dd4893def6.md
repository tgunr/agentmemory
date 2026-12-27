---
type: CommandRun
title: Plex Media Server album metadata query
description: Queried 6 album IDs via Plex API using extracted auth token
resource: agentmemory://observation/obs_mxz0n6jv_23dd4893def6
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "curl REST API", "media metadata retrieval", "commandrun"]
timestamp: 2026-12-22T18:07:04.939550+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A shell command was executed through Python to authenticate to the local Plex Media Server and fetch metadata for six album IDs. The Plex authentication token was extracted from the server's Preferences.xml file, then curl requests returned title, parent title, and leaf count for each album. Most results showed albums attributed to "Three Dog Night" as parent, one returned a "Videos" collection, and one ID returned no data.

## Facts
- Executed shell command via hermes_tools terminal in Python execute_code tool to query local Plex Media Server
- PlexOnlineToken extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep and cut
- Queried http://127.0.0.1:32400/library/metadata/{id} for album IDs 2595, 3153, 7102, 43140, 2260376, 2259988
- IDs 2595, 3153, 7102, 43140 returned album titles with parentTitle "Three Dog Night" and leafCount "1"
- ID 2260376 returned title "Videos", parentTitle "Tommy T", leafCount "26"
- ID 2259988 returned no output data
- Command completed successfully with exit code 0, duration 7808ms, no error message

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- curl REST API
- media metadata retrieval

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_

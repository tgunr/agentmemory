---
type: CommandRun
title: Plex library query via terminal extracted album tracks
description: post_tool_call hook output from terminal command querying Plex Media Server API
resource: agentmemory://observation/obs_mxywn3f6_62d68ef88dc1
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "library metadata children endpoint", "commandrun"]
timestamp: 2026-12-22T16:15:02.418338+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted a Plex authentication token from the server preferences file and used it to query the Plex Media Server API. The command checked server activities (empty), looked for running scanner processes (none found matching the pattern), and retrieved child tracks from album 2259876. Three tracks were returned from the "Almost have it all" compilation by Various Artists, confirming the Plex API is responsive and library metadata is accessible.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Queried Plex API at http://127.0.0.1:32400 for activities, scanner processes, and album children
- Activities endpoint returned empty result
- pgrep for Plex scanner processes returned only the bash wrapper, no Plex Media Scanner process visible
- Album children for ratingKey 2259876 returned 3 tracks: "Almost have it all" (2259961), "Alone" (2259985), "Alone without you" (2259952)
- All tracks belong to album "Almost have it all" by artist "Various Artists" (ratingKey 47816)

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- library metadata children endpoint

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Plex token extraction, library search, and journal log retrieval
description: Local Plex Media Server queried for "Rockin" and recent match logs fetched
resource: agentmemory://observation/obs_mxyu8dyy_2cfac08d29f3
tags: ["Plex Media Server", "Plex API", "PlexOnlineToken", "journalctl", "media matching", "commandrun"]
timestamp: 2026-12-22T15:07:37.018874+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to read the Plex authentication token from Preferences.xml, authenticate to the local Plex Media Server API, search the music library for "Rockin", and print recent server journal entries. The response included Plex search XML for Rockin-related albums and match-log lines showing Plex computing track and album assignment distances, confirming active media matching on the server.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep and cut
- Queried http://127.0.0.1:32400/library/search?query=Rockin with X-Plex-Token header; returned XML MediaContainer with Music results including "Rockin' Down The Road" by Greg And Steve and "20 Best of Rockin' 70's" by Three Dog Night
- Fetched journalctl logs for plexmediaserver from the last 5 minutes, showing track matching candidates such as "spin me beibi one more time", "Synth Solo", and "Spin Spin" with album/track distance scores
- Tool call completed in 870 ms with status ok and no error

## Concepts
- Plex Media Server
- Plex API
- PlexOnlineToken
- journalctl
- media matching

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_

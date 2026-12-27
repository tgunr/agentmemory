---
type: CommandRun
title: Plex poster upload and metadata verification
description: Terminal command uploaded an artist poster and verified thumbnails via Plex API
resource: agentmemory://observation/obs_mxyzvhbg_9defeb30e5aa
tags: ["Plex Media Server API", "Plex token authentication", "SQLite metadata database", "poster upload", "commandrun"]
timestamp: 2026-12-22T17:45:32.524375+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted a Plex Media Server token from Preferences.xml, POSTed an artist poster image to metadata item 2260375 (Tommy T), verified the database row, and downloaded thumbnails for items 2260375 and 2260376. All API calls succeeded with HTTP 200, confirming the poster upload propagated to both metadata items' thumbnails. The command required sudo privileges and was auto-approved despite the privilege escalation flag.

## Facts
- Plex authentication token extracted from Preferences.xml using sudo grep
- POST to http://127.0.0.1:32400/library/metadata/2260375/posters returned HTTP 200 with image/jpeg body /tmp/tt_cover.jpg
- SQLite query on com.plexapp.plugins.library.db returned metadata_items: 2260375|Tommy T|tv.plex.agents.none://2260375|upload://posters/e050af93cf56c0d5a97539d7c1373a620d18d7ff and 2260376|Videos|tv.plex.agents.none://2260376|upload://posters/92717efedc1af24f1e202eadb175205595817686
- Thumb fetch for 2260375 and 2260376 both returned HTTP 200, image/jpeg, 214238 bytes
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval
- Execution duration 4963 ms, exit code 0, no error

## Concepts
- Plex Media Server API
- Plex token authentication
- SQLite metadata database
- poster upload

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/tmp/tt_cover.jpg`
- `/tmp/ttchk_2260375.jpg`
- `/tmp/ttchk_2260376.jpg`

_Importance: 5 · Confidence: 1_

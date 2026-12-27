---
type: CommandRun
title: yt-dlp YouTube Music playlist validation failed
description: Terminal command checked two playlist IDs in /tmp
resource: agentmemory://observation/obs_mxyskymc_1899be285c65
tags: ["yt-dlp", "YouTube Music playlist", "terminal command", "commandrun"]
timestamp: 2026-12-22T14:21:24.420068+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to inspect two YouTube Music playlists using yt-dlp in flat-playlist mode. Both lookups failed: one playlist does not exist, and the other returned HTTP 400 Bad Request due to an invalid argument. The command itself completed successfully (exit code 0) but the yt-dlp subprocesses returned RC=1, with error details captured in .err files.

## Facts
- Command ran in /tmp using yt-dlp --flat-playlist --print on two YouTube Music playlist IDs
- Playlist ID RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4: "The playlist does not exist" (RC=1)
- Playlist ID TMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4: HTTP Error 400 Bad Request "invalid argument" (RC=1)
- Error output saved to RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4.err and TMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4.err
- Tool execution duration: 2169 ms, exit code 0, no tool-level error

## Concepts
- yt-dlp
- YouTube Music playlist
- terminal command

## Files
- `/tmp/RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4.err`
- `/tmp/TMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4.err`

_Importance: 3 · Confidence: 1_

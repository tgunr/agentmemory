---
type: CommandRun
title: Fetch YouTube playlist page to check availability
description: Playlist RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4 returned "does not exist"
resource: agentmemory://observation/obs_mxysnf7f_477c2f1f3988
tags: ["YouTube playlist scraping", "HTTP availability check", "commandrun"]
timestamp: 2026-12-22T14:23:19.227878+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 4
confidence: 1
---
# Summary

Curl fetched the YouTube playlist with a browser user-agent and returned HTTP 200, but the page indicates the playlist does not exist and is unavailable/private. The playlist ID RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4 appears invalid or inaccessible without authentication.

## Facts
- HTTP status code 200 for https://www.youtube.com/playlist?list=RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4
- Page title was "undefined - YouTube"
- Page content contained "playlist does not exist" (1 occurrence)
- Page content contained "private" (31 occurrences), "unavailable"/"Unavailable"/"UNAVAILABLE" (20 total), and "Sign in" (2)
- Temporary files /tmp/pl.html and /tmp/pl2.html were removed after inspection

## Concepts
- YouTube playlist scraping
- HTTP availability check

_Importance: 4 · Confidence: 1_

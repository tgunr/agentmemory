---
type: CommandRun
title: YouTube video availability check via curl
description: Fetched YouTube watch page and parsed playability status
resource: agentmemory://observation/obs_mxz1a5fm_7b93147bf7cd
tags: ["YouTube HTML scraping", "curl HTTP request", "playabilityStatus UNPLAYABLE", "YouTube 動画 unavailable スリードッグナイト", "commandrun"]
timestamp: 2026-12-22T18:24:56.578713+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

Executed Python code that used curl to fetch a YouTube watch page and searched the HTML for "is not available". The response indicated the video is UNPLAYABLE with reason "Video unavailable", though video metadata such as title, artist, album, and duration was still present in the page data.

## Facts
- Tool: execute_code, duration 9430ms, status ok, exit code 0
- Fetched https://www.youtube.com/watch?v=ieXn7Tb7IoA&hl=en with curl and Chrome user agent
- YouTube response playabilityStatus: UNPLAYABLE, reason: Video unavailable
- Video details: videoId ieXn7Tb7IoA, title "On The Way Back Home (Album Version)", artist Three Dog Night, album Hard Labor, length 255 seconds
- Keywords include Japanese: スリードッグナイト, スリー・ドッグ・ナイト, オン・ザ・ウェイ・バック・ホーム
- Channel ID: UChdJeqxlsCTZml6HzCuZ60A

## Concepts
- YouTube HTML scraping
- curl HTTP request
- playabilityStatus UNPLAYABLE
- YouTube 動画 unavailable スリードッグナイト

_Importance: 3 · Confidence: 1_

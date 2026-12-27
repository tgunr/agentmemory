---
type: CommandRun
title: Apple Music top-songs API returned 404 for artist 1888289914
description: post_tool_call terminal hook in /Users/davec/apple-music-add-all
resource: agentmemory://observation/obs_mtr30buw_b9635d7618c6
tags: ["Apple Music API", "artist views top-songs endpoint", "HTTP 404 error", "shell command pipeline", "commandrun"]
timestamp: 2026-09-07T10:12:18.815600+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

The command extracted an artist ID from a search results file, persisted it to artist-id.txt, then queried the Apple Music catalog API for that artist's top songs view. The API responded with HTTP 404 and zero songs, indicating the top-songs view endpoint is unavailable or invalid for this artist/catalog combination.

## Facts
- Artist ID 1888289914 extracted from /tmp/search.json and saved to artist-id.txt
- Apple Music API endpoint /v1/catalog/us/artists/1888289914/views/top-songs returned HTTP 404
- No top songs data returned (total: 0)
- Command used bearer token from dev-token.txt for Authorization header

## Concepts
- Apple Music API
- artist views top-songs endpoint
- HTTP 404 error
- shell command pipeline

## Files
- `/Users/davec/apple-music-add-all`
- `dev-token.txt`
- `/tmp/search.json`
- `artist-id.txt`
- `/tmp/topsongs.json`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Apple Music API views parameter test
description: Testing artist catalog endpoint with views=top-songs
resource: agentmemory://observation/obs_mtr30jiw_c637542beebd
tags: ["Apple Music API", "REST API views parameter", "cURL", "JSON response parsing", "commandrun"]
timestamp: 2026-09-07T10:12:28.754715+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

The command tested the Apple Music Catalog API's views parameter by requesting the top-songs view for a specific artist. The API returned HTTP 200 with a data object containing a views key that includes top-songs, confirming the views parameter functions as expected for this endpoint.

## Facts
- Command executed in /Users/davec/apple-music-add-all
- Authorization token read from dev-token.txt, artist ID from artist-id.txt
- curl GET to https://api.music.apple.com/v1/catalog/us/artists/{ARTIST_ID}?views=top-songs&extend=artistUrl returned HTTP 200
- Response JSON keys: ['data']
- Artist data views field contains: ['top-songs']

## Concepts
- Apple Music API
- REST API views parameter
- cURL
- JSON response parsing

## Files
- `/Users/davec/apple-music-add-all`
- `dev-token.txt`
- `artist-id.txt`
- `/tmp/views.json`

_Importance: 5 · Confidence: 1_

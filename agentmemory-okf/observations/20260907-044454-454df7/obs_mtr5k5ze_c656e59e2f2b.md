---
type: CommandRun
title: Verify deployed BASE fix and API auth behavior
description: curl to playlists API returned 400 without auth; SSH grep found 2 matches of BASE fix in deployed index.html
resource: agentmemory://observation/obs_mtr5k5ze_c656e59e2f2b
tags: ["API authentication", "deployment verification", "BASE URL fix", "commandrun"]
timestamp: 2026-09-07T11:23:43.557524+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

Ran a combined curl and SSH command to verify the deployed application: the playlists API correctly rejects unauthenticated requests with HTTP 400, and the deployed index.html on davec@10.1.2.1 contains 2 instances of the BASE URL fix pattern for api/playlists and api/add-all endpoints.

## Facts
- GET https://pve.polymicro.net/apple-all/api/playlists returned HTTP 400 without authentication
- SSH to davec@10.1.2.1 ran grep -c for 'BASE + .*api/playlists\|BASE + .*api/add-all' on ~/apple-music-add-all/index.html
- grep count returned 2, confirming the deployed file contains the BASE fix
- Command exit code was 0 with no errors

## Concepts
- API authentication
- deployment verification
- BASE URL fix

## Files
- `~/apple-music-add-all/index.html`

_Importance: 5 · Confidence: 1_

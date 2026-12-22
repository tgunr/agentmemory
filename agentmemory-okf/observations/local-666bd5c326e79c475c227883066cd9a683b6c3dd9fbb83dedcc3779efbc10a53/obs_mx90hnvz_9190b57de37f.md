---
type: CommandRun
title: SSH grep of MusicKit index.html on remote server
description: Inspected apple-music-add-all frontend source via terminal
resource: agentmemory://observation/obs_mx90hnvz_9190b57de37f
tags: ["MusicKit JS", "SSH remote code inspection", "Apple Music API integration", "authHeaders", "apiCall", "commandrun"]
timestamp: 2026-12-04T13:20:46.895518+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 4
confidence: 1
---
# Summary

A terminal command used SSH to remotely inspect the Apple Music integration frontend on 10.1.2.1. The output reveals MusicKit JS initialization, an authorize/unauthorize flow, BASE URL resolution, and helper functions apiCall and authHeaders that inject the MusicKit user token into API requests to a local /api/search endpoint. This indicates a web app that proxies Apple Music search through its own backend using the MusicKit user token for authentication.

## Facts
- SSH command executed against root@10.1.2.1 with ConnectTimeout=10
- Target file: /home/davec/apple-music-add-all/index.html, lines 1-150
- Grep patterns matched: authHeaders, apiCall, BASE =, music
- Line 76: BASE derived from script URL pathname, fallback '/apple-all'
- Line 92: music = MusicKit.getInstance() initializes Apple MusicKit
- Line 131: async function apiCall(url, headers) defined
- Line 137-138: authHeaders() sets x-user-token from music?.musicUserToken
- Line 148: apiCall used for /api/search?term= endpoint
- Command exit code 0, status ok, duration 367ms

## Concepts
- MusicKit JS
- SSH remote code inspection
- Apple Music API integration
- authHeaders
- apiCall

## Files
- `/home/davec/apple-music-add-all/index.html`

_Importance: 4 · Confidence: 1_

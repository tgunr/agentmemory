---
type: FileRead
title: Read Music Vault server.js for Apple Music add-all tool
description: cat /Users/davec/apple-music-add-all/server.js
resource: agentmemory://observation/obs_mtr4wwew_2ce753efe63c
tags: ["Node.js HTTP server", "Apple Music API", "JWT ES256 developer token", "MusicKit Music-User-Token", "rate-limit retry with exponential backoff", "fileread"]
timestamp: 2026-09-07T11:05:38.063554+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

Read server.js, the backend for Music Vault—a local Apple Music "add all" utility. It implements developer token generation, Apple Music API fetching with rate-limit retry, and endpoints for playlist creation and batch track addition using MusicKit user tokens. The file contents were truncated mid-output.

## Facts
- Node.js HTTP server listening on PORT 8443, HOST 127.0.0.1
- Serves UI, proxies Apple Music catalog calls (CORS), and performs playlist creation + batch track addition using MusicKit Music-User-Token
- Generates cached ES256 JWT developer tokens from AuthKey .p8 file with KEY_ID F3XZ4UXFSS and TEAM_ID BG856GB4D8
- Apple Music API client retries up to 5 times with exponential backoff/jitter on 429 rate limits
- File output truncated after pagingURLs helper; full contents not captured

## Concepts
- Node.js HTTP server
- Apple Music API
- JWT ES256 developer token
- MusicKit Music-User-Token
- rate-limit retry with exponential backoff

## Files
- `/Users/davec/apple-music-add-all/server.js`

_Importance: 5 · Confidence: 1_

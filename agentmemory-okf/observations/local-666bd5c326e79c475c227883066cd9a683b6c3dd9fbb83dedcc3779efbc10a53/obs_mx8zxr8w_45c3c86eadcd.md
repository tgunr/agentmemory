---
type: FileRead
title: Read remote Apple Music server.js via SSH
description: SSH to 10.1.2.1 to inspect /home/davec/apple-music-add-all/server.js
resource: agentmemory://observation/obs_mx8zxr8w_45c3c86eadcd
tags: ["Apple Music API", "ES256 JWT developer token", "MusicKit user token", "Node.js HTTP server", "rate limit retry", "fileread"]
timestamp: 2026-12-04T13:05:18.128512+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

An SSH command was executed to read server.js on a remote host at 10.1.2.1. The file contains a Node.js HTTP server that proxies Apple Music API requests, handles CORS, signs ES256 developer tokens via a P8 private key, and performs playlist creation plus batch track addition using MusicKit user tokens. It includes rate-limit retry logic with exponential backoff.

## Facts
- Command: ssh -o ConnectTimeout=10 root@10.1.2.1 'cat -n /home/davec/apple-music-add-all/server.js'
- File is a Node.js HTTP server for Apple Music "add all" functionality
- Uses ES256 JWT developer token signed with AuthKey_F3XZ4UXFSS.p8 (KEY_ID: F3XZ4UXFSS, TEAM_ID: BG856GB4D8)
- Server runs on PORT 8443, HOST 127.0.0.1, base path /apple-all
- Proxies Apple Music API calls with CORS handling, Music User Token support, playlist creation, and batch track addition
- Implements rate limit handling (429) with Retry-After and exponential backoff with jitter (max 15s)
- Developer token cached for 30 days with 5-minute refresh margin

## Concepts
- Apple Music API
- ES256 JWT developer token
- MusicKit user token
- Node.js HTTP server
- rate limit retry

## Files
- `/home/davec/apple-music-add-all/server.js`

_Importance: 5 · Confidence: 1_

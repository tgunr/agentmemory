---
type: FileRead
title: Inspected Hermes PopClip extension Config.plist and file sizes
description: PopClip extension at /tmp/hpc-ZhnPZo/Hermes.popclipext
resource: agentmemory://observation/obs_mxyjyweg_00e69fccb295
tags: ["PopClip extension", "Config.plist manifest", "Hermes API client", "fileread"]
timestamp: 2026-12-22T10:20:18.184244+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

Read the PopClip extension manifest to understand its configuration surface and user-facing options. The extension sends selected/clipboard text to a Hermes API server, supports send vs ask modes, and stores the API key in the macOS keychain. Remaining plist content and file line counts were cut off by truncation.

## Facts
- Extension name "Hermes", identifier com.davec.popclip.hermes, icon symbol:paperplane
- Requires macOS 13.5+ and PopClip 5992+, network entitlement
- Options: endpoint (Hermes URL, default http://127.0.0.1:8642), apiKey (secret stored in local keychain), conversation (optional X-Hermes-Session-Key), mode (send or ask, default send)
- Output truncated before completing remaining options and wc -l line counts

## Concepts
- PopClip extension
- Config.plist manifest
- Hermes API client

## Files
- `/tmp/hpc-ZhnPZo/Hermes.popclipext/Config.plist`

_Importance: 3 · Confidence: 1_

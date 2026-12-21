---
type: FileRead
title: Viewer API client with bearer token auth
description: Read lines 1249-1273 of viewer index.html showing fetch wrapper
resource: agentmemory://observation/obs_mrtmdhqk_cdbfcdbe7f2b
tags: ["fetch API client", "bearer token authentication", "REST wrapper", "401 auth prompt handling", "fileread"]
timestamp: 2026-07-20T19:30:33.351734+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Read a section of the viewer's index.html revealing the API client implementation. The api() function constructs REST URLs, injects a bearer token from getViewerToken() into the Authorization header, handles 401 responses by prompting for auth, and returns parsed JSON or null on failure. apiGet and apiPost are thin wrappers around this core function.

## Facts
- File: /Volumes/AI/agentmemory/src/viewer/index.html (4210 lines, 201485 bytes)
- async function api(path, opts) builds URL as REST + '/agentmemory/' + path
- Retrieves token via getViewerToken() and sets Authorization: Bearer header if absent
- On 401 response calls showViewerAuthPrompt(); on other errors logs warning and returns null
- apiGet(path) and apiPost(path, body) are convenience wrappers around api()
- Read was truncated at line 1273; continue at offset=1274

## Concepts
- fetch API client
- bearer token authentication
- REST wrapper
- 401 auth prompt handling

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_

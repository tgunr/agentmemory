---
type: Search
title: Viewer network config and token lookup in index.html
description: Grep for REST/WS_URL origin and getViewerToken usage
resource: agentmemory://observation/obs_mrtm5rcc_1e338028b1f2
tags: ["viewer network configuration", "REST/WS endpoint resolution", "viewer token auth", "search"]
timestamp: 2026-07-20T19:24:32.553721+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

Searched the viewer HTML for how REST/WebSocket endpoints and viewer tokens are resolved. The viewer derives REST and WS URLs from window.location, with fallback ports 3111/3113, and obtains a viewer token via getViewerToken().

## Facts
- File: src/viewer/index.html
- Lines 1036-1068: REST and WS_URL derived from window.location.origin/hostname based on port (3111/3113)
- Line 1040 declares REST, WS_URL, WS_DIRECT_URL, wsPort
- Line 1217 defines getViewerToken()
- Line 1253 calls getViewerToken() to set viewerToken
- Line 1446 reads tokenBudget from URL search params (default 2000)
- Line 3180 references API at http://localhost:3111/agentmemory/actions in help text

## Concepts
- viewer network configuration
- REST/WS endpoint resolution
- viewer token auth

## Files
- `src/viewer/index.html`

_Importance: 4 · Confidence: 1_

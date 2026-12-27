---
type: Search
title: WebSocket URL handling references in electron-main.mjs
description: grep for wsUrl/gateway ws patterns in built desktop main bundle
resource: agentmemory://observation/obs_mt3dmnls_a1d40b395f8b
tags: ["WebSocket URL resolution", "gateway WebSocket probe", "remote headers by URL", "search"]
timestamp: 2026-08-21T20:03:08.412167+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Grep of the built electron-main.mjs revealed the WebSocket URL pipeline: resolveWsUrl for local resolution, buildGatewayWsUrlWithTicket for remote ticketed URLs, rememberRemoteWsHeaders for header association, and probeGatewayWebSocket for connectivity probing. These are the touchpoints for debugging gateway WebSocket connection issues.

## Facts
- resolveWsUrl() called at line 2594, returns { ok, wsUrl }
- probeGatewayWebSocket(wsUrl, options) defined at line 5628, constructs WebSocket with optional headers
- registryGatewayWsUrl(connection, wsUrl) defined at line 12942
- buildGatewayWsUrlWithTicket(baseUrl, ticket) used at lines 22988 and 23798 to construct authenticated ws URLs
- rememberRemoteWsHeaders(wsUrl, headers) defined at line 23378, stores headers keyed by wsUrl in remoteWsHeadersByUrl map
- connection.wsUrl property used for remote gateway connections (lines 13145, 22992, 23811)

## Concepts
- WebSocket URL resolution
- gateway WebSocket probe
- remote headers by URL

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 4 · Confidence: 1_

---
type: FileRead
title: Read viewer index.html WebSocket routing and tab management
description: /Volumes/AI/agentmemory/src/viewer/index.html lines 3670-3739
resource: agentmemory://observation/obs_mrtmf01m_233ba986ab0d
tags: ["WebSocket message routing", "tab state management", "feature flag banners", "single-page application navigation", "fileread"]
timestamp: 2026-07-20T19:31:43.733825+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

The agent read a section of the viewer's index.html containing WebSocket message handling, tab state routing, and feature flag banner rendering. This shows how observation payloads flow from WebSocket sync events into the timeline, dashboard, and activity views, and how tab state stays synchronized with browser navigation events.

## Facts
- File is 4210 total lines, 201485 bytes; read was truncated at offset 3740
- WebSocket sync events parse item data, validate with looksLikeObservation, and route via routeWsMessage
- routeWsMessage updates timeline observations (unshift or replace by id), reloads dashboard, and prepends to activity observations based on activeTab
- Tab navigation binds click handlers to tab-bar buttons and [data-tab-link] elements; hashchange and popstate trigger syncTabFromRoute
- Feature flag system includes getDismissedFlags, dismissFlags, and renderFlagBanners for per-flag off-state banners

## Concepts
- WebSocket message routing
- tab state management
- feature flag banners
- single-page application navigation

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 4 · Confidence: 1_

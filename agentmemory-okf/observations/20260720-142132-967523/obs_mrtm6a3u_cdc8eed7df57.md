---
type: FileRead
title: Read viewer index.html
description: Inspecting tab loading logic and dashboard data fetching
resource: agentmemory://observation/obs_mrtm6a3u_cdc8eed7df57
tags: ["lazy loading", "tabbed navigation", "asynchronous data fetching", "Promise.all", "fileread"]
timestamp: 2026-07-20T19:24:56.871744+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

The user is examining the client-side JavaScript within `index.html` to understand how the application manages its different view states and data fetching requirements. This provides insight into the dashboard's dependencies and the overall architecture of the viewer component.

## Facts
- The viewer uses a tab-based navigation system controlled by a `loadTab` function.
- `loadTab` implements lazy loading for various views: dashboard, graph, memories, timeline, sessions, lessons, actions, crystals, audit, activity, profile, and replay.
- `loadDashboard` fetches multiple data points concurrently via `apiGet` calls including health, sessions, memories, graph stats, audit, semantic, procedural, relations, lessons, and crystals.

## Concepts
- lazy loading
- tabbed navigation
- asynchronous data fetching
- Promise.all

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_

---
type: FileRead
title: Read plugin.ts API definitions
description: Inspecting Hermes plugin host capabilities
resource: agentmemory://observation/obs_mxmwu1rl_eeda4b99d60a
tags: ["plugin architecture", "lifecycle management", "disposer pattern", "namespace-scoped API", "fileread"]
timestamp: 2026-12-14T06:47:12.753932+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The user inspected a specific range of lines in `apps/desktop/src/contrib/plugin.ts` to understand the available host API for plugin developers. This reveals the lifecycle management patterns and communication protocols (REST/WebSocket) provided by the Hermes host.

## Facts
- The plugin API provides scoped lifecycle management via disposers.
- Supported capabilities include: onDispose, onEvent, setTimeout, setInterval, addEventListener, rest (HTTP), socket (WebSocket), os (native), pet (UI), and runAction (app navigation).
- Timers and event listeners are automatically cleaned up when the plugin unloads/disables.
- The `rest` method uses a namespace-scoped `/api/plugins/<id>` endpoint.

## Concepts
- plugin architecture
- lifecycle management
- disposer pattern
- namespace-scoped API

## Files
- `apps/desktop/src/contrib/plugin.ts`

_Importance: 5 · Confidence: 1_

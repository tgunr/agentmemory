---
type: FileRead
title: Inspect connection type definitions in global.d.ts
description: DesktopRegistryConnection, DesktopConnectionsRegistry, HermesConnection interfaces
resource: agentmemory://observation/obs_muo2oqhm_3b97fbcf4185
tags: ["IPC type contract", "connection registry", "secret boundary", "fileread"]
timestamp: 2026-09-30T12:19:41.716848+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read the relevant TypeScript interface definitions for desktop connection registry and Hermes connection. These types define the shape of connection config flowing between main and renderer processes, including secret-handling constraints.

## Facts
- DesktopRegistryConnection defined at src/global.d.ts:1084 with fields id, kind, label, url?, authMode?, org?, host?, user?, port?, keyPath?, remoteHermesPath?, remoteProfile?, tokenSet, tokenPreview, plus headerNames
- DesktopConnectionsRegistry defined at src/global.d.ts:1111 with version, primary, launchMode? ('last-used' | 'primary')
- HermesConnection defined at src/global.d.ts:918 with baseUrl, mode ('local' | 'remote'), authMode, remoteHost/Identity/Kind, remoteHermesVersion, isFullscreen, nativeOverlayWidth, source, etc.
- Cloud saved-config entries resolve to remote connections; mode never carries 'cloud'
- Extra gateway header values are secrets and never cross IPC; only names stored

## Concepts
- IPC type contract
- connection registry
- secret boundary

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/global.d.ts`

_Importance: 3 · Confidence: 1_

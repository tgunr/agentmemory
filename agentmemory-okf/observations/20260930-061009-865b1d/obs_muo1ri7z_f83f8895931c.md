---
type: FileRead
title: Read connection-registry-state.ts (nanostores registry state)
description: Desktop connection registry state atom and helpers
resource: agentmemory://observation/obs_muo1ri7z_f83f8895931c
tags: ["nanostores", "connection registry", "desktop topology", "Electron bridge", "fileread"]
timestamp: 2026-09-30T11:53:51.350392+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read a small nanostores module defining the desktop connections registry state. It provides the shared atom plus two helpers: looking up a connection's kind by id and determining whether the current topology is registry-based (failing closed during the async cache-load window).

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connection-registry-state.ts (18 lines)
- Exports $connectionsRegistry atom of type DesktopConnectionsRegistry | null, initialized to null
- registryConnectionKind(connectionId) returns the DesktopConnectionKind for a matching connection id, or undefined
- hasRegistryTopology() returns true when registry is non-null OR window.hermesDesktop.connections.list exists (treats bridge window as registry topology; only older Desktop without registry capability is legacy)
- Null registry represents legacy profile-only Desktop topology; once Electron publishes a registry, profile names are source-local and not owners

## Concepts
- nanostores
- connection registry
- desktop topology
- Electron bridge

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connection-registry-state.ts`

_Importance: 3 · Confidence: 1_

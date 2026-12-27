---
type: Search
title: Found connection registry initialization in connections.ts
description: search_files located refreshConnectionsRegistry and initializeConnectionsRegistry implementations
resource: agentmemory://observation/obs_mtd811m3_645b023ac2ef
tags: ["connection registry initialization", "Electron desktop bridge", "renderer cache refresh", "search"]
timestamp: 2026-08-28T17:24:03.816670+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A file search for connection registry patterns found the implementations of refreshConnectionsRegistry and initializeConnectionsRegistry in connections.ts. refreshConnectionsRegistry pulls the desktop connections registry from Electron's local registry via bridge.list() (no backend contact) and stores it with setConnectionsRegistry. initializeConnectionsRegistry wraps this for boot-time restore with early return guards.

## Facts
- refreshConnectionsRegistry() at line 108 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts
- It reads the renderer cache via bridge.list() from window.hermesDesktop.connections without contacting a backend
- initializeConnectionsRegistry() at line 191 calls refreshConnectionsRegistry() and returns early if no registry or restore already attempted
- setConnectionsRegistry(registry) persists the fetched registry

## Concepts
- connection registry initialization
- Electron desktop bridge
- renderer cache refresh

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 5 · Confidence: 1_

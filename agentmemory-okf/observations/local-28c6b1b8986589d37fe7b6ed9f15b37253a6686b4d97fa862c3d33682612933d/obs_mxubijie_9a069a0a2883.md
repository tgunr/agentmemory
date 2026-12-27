---
type: FileRead
title: Inspect route-owner.ts for NEW_CHAT_ROUTE and session route ownership
description: Grep and read of ~/.hermes/hermes-agent/apps/desktop/src/lib/route-owner.ts
resource: agentmemory://observation/obs_mxubijie_9a069a0a2883
tags: ["route ownership", "session routing", "URL query parameter parsing", "route pathname normalization", "connection/profile routing", "fileread"]
timestamp: 2026-12-19T11:12:33.350041+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 2
confidence: 1
---
# Summary

A terminal command grepped for NEW_CHAT_ROUTE and printed the first 60 lines of route-owner.ts, exposing helpers that map URL query parameters to session route ownership. This clarifies the desktop app's routing defaults and connection/profile resolution logic.

## Facts
- NEW_CHAT_ROUTE is exported as '/' at line 3 of lib/route-owner.ts.
- routePathname strips the query string and hash fragment from a router target pathname.
- normalizedRouteOwner falls back to LOCAL_CONNECTION_ID for connectionId and 'default' for profile, preferring targetProfile over profile.
- sessionRouteOwner parses 'connection' and 'profile' query params; a non-local connection takes precedence, while a local connection with a profile returns a local owner, otherwise it returns null.
- The file imports LOCAL_CONNECTION_ID from '@hermes/shared'.

## Concepts
- route ownership
- session routing
- URL query parameter parsing
- route pathname normalization
- connection/profile routing

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/lib/route-owner.ts`

_Importance: 2 · Confidence: 1_

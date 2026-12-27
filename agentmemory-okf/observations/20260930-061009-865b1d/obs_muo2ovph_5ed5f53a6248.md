---
type: FileRead
title: Read connection descriptor type fields from src/global.d.ts
description: Lines 934-952 of TypeScript global declaration file
resource: agentmemory://observation/obs_muo2ovph_5ed5f53a6248
tags: ["TypeScript type definitions", "connection descriptor", "registry routing", "backend profile", "fileread"]
timestamp: 2026-09-30T12:19:48.481875+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

Read TypeScript type definition fields from src/global.d.ts lines 934-952. The fields describe a connection descriptor with properties for registry-scoped routing, profile assignment, and shared-primary backend identification. This matters for understanding how the desktop app manages backend connections and routing.

## Facts
- File path: ~/.hermes/hermes-agent/apps/desktop/src/global.d.ts
- Read lines 934-952 showing TypeScript type fields
- Fields include: source?, token, wsUrl, logs, profile?, connectionId?, registryScoped?, sharedPrimary?
- registryScoped is true only when getConnectionFor explicitly resolved a v2 registry route
- sharedPrimary is true only when profile is a request scope on the shared primary backend
- Exit code was 0 with no error

## Concepts
- TypeScript type definitions
- connection descriptor
- registry routing
- backend profile

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/global.d.ts`

_Importance: 2 · Confidence: 1_

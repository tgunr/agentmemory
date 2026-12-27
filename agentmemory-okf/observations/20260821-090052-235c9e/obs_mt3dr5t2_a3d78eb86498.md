---
type: CommandRun
title: Grep found local route resolution and pool key logic in electron-main.mjs
description: Searched resolveRegistryLocalRoute, resolveLocalRoute, poolKey, localRoute patterns
resource: agentmemory://observation/obs_mt3dr5t2_a3d78eb86498
tags: ["local route resolution", "connection pooling", "delegate pattern", "electron main process", "backend pool", "commandrun"]
timestamp: 2026-08-21T20:06:38.627886+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A terminal grep located local route resolution and connection pooling logic in the Electron main process bundle. The code distinguishes delegated vs non-delegated local routes by prefixing poolKey with LOCAL_CONNECTION_ID, and tracks active local connections in a backend pool map. This reveals how local agent connections are managed and when local enumeration should be deferred.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- resolveRegistryLocalRoute defined at line 3096; returns delegate:false with poolKey prefixed by backendScopePrefix(LOCAL_CONNECTION_ID)+profileKey, or delegate:true with poolKey: profileKey
- shouldDeferLocalEnumeration defined at line 3103; defers when no poolKey starts with a given prefix
- localRouteFallbackProfiles defined at line 12880
- resolveRegistryLocalRoute called at line 24482; poolKey used in backendPool get/set/delete around lines 24489-24521
- Line 24664 extracts poolKey from opts.poolKey || profile

## Concepts
- local route resolution
- connection pooling
- delegate pattern
- electron main process
- backend pool

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 5 · Confidence: 1_

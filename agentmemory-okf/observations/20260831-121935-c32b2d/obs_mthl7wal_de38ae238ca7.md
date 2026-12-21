---
type: CommandRun
title: grep reveals MCP agent memory API route and trigger registrations
description: Inspected ~/MCP_Local/agentmemory/dist/index.mjs for api::facet-tag and /agentmemory/memories
resource: agentmemory://observation/obs_mthl7wal_de38ae238ca7
tags: ["MCP agent memory SDK registerFunction/registerTrigger", "HTTP trigger api_path routing", "KV.memories storage", "commandrun"]
timestamp: 2026-08-31T18:44:23.227011+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

A terminal grep of the built agent memory bundle exposed the SDK function and trigger wiring: api::facet-tag forwards validated tag payloads to mem::facet-tag, while memory endpoints serve GET /agentmemory/memories and GET /agentmemory/memories/:id from KV storage. Every route is guarded by checkAuth against a shared secret.

## Facts
- sdk.registerFunction("api::facet-tag") validates targetId/dimension/value then triggers mem::facet-tag via sdk.trigger
- HTTP trigger registers api::facet-tag at /agentmemory/facets
- api::memory-by-id fetches from KV.memories by path param id and exposes GET /agentmemory/memories/:id
- api::memories exposes GET /agentmemory/memories
- All API functions use checkAuth(req, secret) for authorization

## Concepts
- MCP agent memory SDK registerFunction/registerTrigger
- HTTP trigger api_path routing
- KV.memories storage

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 5 · Confidence: 1_

---
type: Search
title: Found 4 status-related API path triggers in api.ts
description: search_files pattern "api_path.*status|status.*api_path" on *.ts files
resource: agentmemory://observation/obs_mwutxx4t_3b3c8ef3b137
tags: ["HTTP trigger registration", "status API endpoints", "API path configuration", "search"]
timestamp: 2026-11-24T15:08:41.597093+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A search_files query scanned TypeScript files for configurations pairing api_path with status and found four HTTP GET trigger registrations in a single triggers file, exposing status endpoints for graph indexing, general status, consolidation, and routines.

## Facts
- search_files returned 4 matches, all in /Users/davec/MCP_Local/agentmemory/src/triggers/api.ts
- Line 579: sdk.registerTrigger type "http", function_id "api::graph-index-status", api_path "/agentmemory/graph/index", method GET
- Line 717: config api_path "/agentmemory/status", method GET
- Line 2954: config api_path "/agentmemory/consolidation/status", method GET
- Line 3490: config api_path "/agentmemory/routines/status", method GET

## Concepts
- HTTP trigger registration
- status API endpoints
- API path configuration

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_

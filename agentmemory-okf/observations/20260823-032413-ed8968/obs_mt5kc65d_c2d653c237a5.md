---
type: FileRead
title: Read API route registrations for export/import/relations in api.ts
description: Lines 1380-1419 of 3303 in agentmemory triggers API
resource: agentmemory://observation/obs_mt5kc65d_c2d653c237a5
tags: ["HTTP trigger registration", "API route handlers", "authentication middleware", "export/import endpoints", "request validation", "fileread"]
timestamp: 2026-08-23T08:46:28.895587+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 3
confidence: 1
---
# Summary

Read a portion of the agentmemory API trigger definitions covering the export and import endpoints plus the start of the relations endpoint. These show the pattern of thin HTTP trigger wrappers that authenticate, validate input, then delegate to mem::* functions, which is useful for understanding the API surface when adding or modifying endpoints.

## Facts
- File: /Users/davec/MCP_Local/agentmemory/src/triggers/api.ts, 3303 total lines, 126381 bytes
- api::export handler calls sdk.trigger with function_id "mem::export", validates payload.offset as non-negative integer, returns status_code 200
- api::export registered as HTTP trigger with api_path "/agentmemory/export" and http_method "GET"
- api::import handler accepts { exportData: unknown; strategy?: "merge" | "replace" | "skip" }
- api::import returns 400 with error "exportData is required" if body.exportData missing, otherwise triggers "mem::import" and returns 200
- api::import registered as HTTP trigger with api_path "/agentmemory/import" and http_method "POST"
- Both handlers call checkAuth(req, secret) first and return authErr if present
- api::relations handler begins at line 1417, accepting { sourceId: string; targetId: string; type: string }

## Concepts
- HTTP trigger registration
- API route handlers
- authentication middleware
- export/import endpoints
- request validation

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 3 · Confidence: 1_

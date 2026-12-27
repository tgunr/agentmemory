---
type: file_edit
title: Changed /agentmemory/export HTTP method from GET to POST
description: In src/triggers/api.ts
resource: agentmemory://observation/obs_mt5lbroz_f2d3cdd252d0
tags: ["HTTP trigger registration", "API method change", "file_edit"]
timestamp: 2026-08-23T09:14:09.773185+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 6
confidence: 1
---
# Summary

The export endpoint's HTTP trigger was changed from GET to POST, likely because exporting data involves a request body or side effects better suited to POST. This is a breaking API change for any clients calling GET /agentmemory/export.

## Facts
- File: /Users/davec/MCP_Local/agentmemory/src/triggers/api.ts
- Trigger function_id: api::export
- api_path: /agentmemory/export
- http_method changed from GET to POST

## Concepts
- HTTP trigger registration
- API method change

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 6 · Confidence: 1_

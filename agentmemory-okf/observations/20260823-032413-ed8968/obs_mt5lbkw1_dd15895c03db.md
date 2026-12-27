---
type: FileRead
title: Read agentmemory api.ts triggers section
description: Lines 1407-1414 of 3321 showing export/import API trigger registration
resource: agentmemory://observation/obs_mt5lbkw1_dd15895c03db
tags: ["HTTP trigger registration", "agentmemory API", "fileread"]
timestamp: 2026-08-23T09:14:00.955531+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 2
confidence: 1
---
# Summary

A partial read of the api.ts trigger file revealed registration of an HTTP GET trigger for the export endpoint and the start of an import function registration. The file is large, so only a small slice was returned.

## Facts
- File: /Users/davec/MCP_Local/agentmemory/src/triggers/api.ts (3321 total lines)
- Lines 1407-1414 show sdk.registerTrigger for type "http", function_id "api::export", config api_path "/agentmemory/export", http_method "GET"
- Line 1413 begins sdk.registerFunction "api::import"
- Output truncated; hint suggests offset=1415 to continue

## Concepts
- HTTP trigger registration
- agentmemory API

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 2 · Confidence: 1_

---
type: Search
title: Searched TypeScript files for status_code and API interface patterns
description: Searched *.ts in /Users/davec/MCP_Local/agentmemory/src for Response/ApiRequest/status_code/query_params
resource: agentmemory://observation/obs_mt5l2d6o_6edab13d2b2c
tags: ["TypeScript interface", "HTTP status codes", "API response structure", "file search pattern matching", "search"]
timestamp: 2026-08-23T09:06:51.062103+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 2
confidence: 1
---
# Summary

A file search was performed for API-related TypeScript patterns. The only file containing matches was mcp/server.ts, which defines and uses status_code extensively across many lines, returning HTTP-style status codes (200, 400, 401) in response bodies. The other searched patterns (interface Response, type Response, interface ApiRequest, query_params) did not produce matches.

## Facts
- Search matched 50 total occurrences across TypeScript files
- All matches were found in /Users/davec/MCP_Local/agentmemory/src/mcp/server.ts
- Line 16 defines status_code: number in an interface
- Matches include status_code values of 200 (success) and 400/401 (client errors) throughout server.ts
- No matches were found for interface Response, type Response, interface ApiRequest, or query_params in the searched files

## Concepts
- TypeScript interface
- HTTP status codes
- API response structure
- file search pattern matching

## Files
- `/Users/davec/MCP_Local/agentmemory/src/mcp/server.ts`

_Importance: 2 · Confidence: 1_

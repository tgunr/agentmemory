---
type: Search
title: Discovered agentmemory API routes and compression handler
description: Searched src/triggers/api.ts for /agentmemory/ paths
resource: agentmemory://observation/obs_mxugnrfr_4cd415845fee
tags: ["MCP SDK trigger registration", "HTTP API route mapping", "agentmemory compression endpoint", "triggers/api.ts", "search"]
timestamp: 2026-12-19T13:36:34.983241+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

Explored the agentmemory MCP agent's API trigger file to map exposed HTTP endpoints. Found compression and observations route groups, plus the compress-file handler that authenticates, validates a filePath parameter, and delegates to an internal mem::compress-file trigger. This establishes how file compression is exposed over HTTP in the system.

## Facts
- Command ran in /opt/mcp/agentmemory, grep found unique paths: /agentmemory/compression, /agentmemory/compression/retry, /agentmemory/observations, /agentmemory/observations/locate, /agentmemory/sessions
- Line 993 registers api_path "/agentmemory/compression" for a trigger
- Lines 996-1003 register trigger "api::compression-retry" with POST /agentmemory/compression/retry
- Lines 1005-1018 define sdk.registerFunction "api::compress-file" handling HTTP POST with { filePath: string } body
- compress-file checks auth via checkAuth(req, secret), validates filePath is non-empty, then triggers sdk.trigger("mem::compress-file", ...)

## Concepts
- MCP SDK trigger registration
- HTTP API route mapping
- agentmemory compression endpoint
- triggers/api.ts

## Files
- `/opt/mcp/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_

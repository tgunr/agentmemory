---
type: discovery
title: Inspected sessions API implementation in agentmemory dist bundle
description: Ran grep and sed on /opt/mcp/agentmemory/dist/index.mjs around lines 27600-27720
resource: agentmemory://observation/obs_my1cxfa0_2cc566e7ca8b
tags: ["HTTP API", "session listing", "cursor pagination", "KV store", "agent memory", "discovery"]
timestamp: 2026-12-24T09:26:30.552159+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 5
confidence: 1
---
# Summary

The terminal inspected the compiled agentmemory bundle to verify the sessions API implementation, revealing a GET /agentmemory/sessions endpoint with auth, filtering, pagination, and summary enrichment, followed by the observations endpoint. This clarifies how session data is listed, scoped by agent, and consumed downstream.

## Facts
- Line 27649 shows api_path "/agentmemory/sessions" with http_method GET for function_id "api::sessions"
- api::sessions runs checkAuth, lists sessions from KV.sessions, supports agentId wildcard "*" filter, time bounds, project/status/text filters, cursor-based pagination, and enriches sessions with summaries from KV.summaries in batches of 10
- Immediately after, api::observations function begins, requiring a sessionId query parameter

## Concepts
- HTTP API
- session listing
- cursor pagination
- KV store
- agent memory

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Grep facets/query in agentmemory dist bundle
description: Inspected ~/MCP_Local/agentmemory/dist/index.mjs for facet endpoint wiring
resource: agentmemory://observation/obs_mthm18l8_fcf6d8945a8d
tags: ["HTTP function registration", "SDK trigger", "API endpoint wiring", "agentmemory", "commandrun"]
timestamp: 2026-08-31T19:07:12.186227+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

The agent searched the compiled agentmemory SDK bundle for the facets/query endpoint. The output revealed two HTTP function registrations: api::facet-query mapped to POST /agentmemory/facets/query, and api::facet-get which enforces authentication and a required targetId parameter before triggering the internal mem::facet-get function.

## Facts
- Command: grep -B3 -A15 'facets/query' ~/MCP_Local/agentmemory/dist/index.mjs | head -30
- Found sdk.registerFunction("api::facet-query", ...) with config.api_path = "/agentmemory/facets/query" and http_method = "POST"
- Found sdk.registerFunction("api::facet-get", ...) which calls checkAuth(req, secret) and requires targetId query param (returns 400 if missing)
- api::facet-get triggers function_id "mem::facet-get" via sdk.trigger

## Concepts
- HTTP function registration
- SDK trigger
- API endpoint wiring
- agentmemory

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Discovered api::facet-query API endpoint implementation
description: grep output from ~/MCP_Local/agentmemory/dist/index.mjs
resource: agentmemory://observation/obs_mthlk62p_3b9c9007e399
tags: ["SDK function registration", "HTTP trigger routing", "API authentication middleware", "function delegation via sdk.trigger", "commandrun"]
timestamp: 2026-08-31T18:53:55.772905+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

A terminal grep command extracted the implementation of the api::facet-query SDK function from the built dist/index.mjs. The function exposes a POST endpoint at /agentmemory/facets/query, enforces authentication through checkAuth, and forwards the request body to the internal mem::facet-query function. This reveals the agent memory facet query API routing and auth pattern.

## Facts
- Function api::facet-query is registered in dist/index.mjs with POST http_method
- HTTP trigger path is /agentmemory/facets/query
- Handler performs auth check via checkAuth(req, secret) before executing
- Delegates to internal function mem::facet-query via sdk.trigger with request body as payload
- Adjacent function api::facet-get is also registered in the same file

## Concepts
- SDK function registration
- HTTP trigger routing
- API authentication middleware
- function delegation via sdk.trigger

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 5 · Confidence: 1_

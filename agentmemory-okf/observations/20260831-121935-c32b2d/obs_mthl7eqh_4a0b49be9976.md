---
type: Search
title: Extracted agentmemory API routes from dist bundle
description: grep on ~/MCP_Local/agentmemory/dist/index.mjs, lines 40-80 of unique matches
resource: agentmemory://observation/obs_mthl7eqh_4a0b49be9976
tags: ["API route discovery", "Express route strings", "agentmemory", "MCP server endpoints", "search"]
timestamp: 2026-08-31T18:44:00.467939+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

A terminal grep extracted unique agentmemory route strings from the compiled dist bundle, revealing the full set of HTTP endpoints exposed by the agentmemory service. The results cover memory management, graph operations, MCP protocol endpoints, mesh synchronization, and health checks. This provides a complete inventory of the service's API surface for integration or documentation purposes.

## Facts
- Command searched for string literals matching /agentmemory/[a-z/-]* in dist/index.mjs
- Routes span governance, graph, leases, lessons, mcp, mesh, metrics, obsidian, and health endpoints
- Notable routes include /agentmemory/mcp/call, /agentmemory/graph/query, /agentmemory/observations, /agentmemory/reflect
- Exit code was 0 with no error output

## Concepts
- API route discovery
- Express route strings
- agentmemory
- MCP server endpoints

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Inspect agentmemory dist build for facet tools and externalId support
description: terminal inspection of ~/MCP_Local/agentmemory/dist/standalone.mjs
resource: agentmemory://observation/obs_mthl6rir_3e778304bfb2
tags: ["agentmemory MCP server", "facet tags with AND/OR query logic", "tool registration in standalone build", "external ID mapping", "commandrun"]
timestamp: 2026-08-31T18:43:30.376923+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

A terminal command was run to check the agentmemory MCP package build output for external ID support and facet-based query tools. Facet tools (memory_facet_tag, memory_facet_query) exist in the standalone build, but no externalId/external_id references were found in standalone.mjs. This informs further integration work with the agentmemory MCP server.

## Facts
- dist/ directory contains cli.mjs, config-ChC9EtgV.mjs, connect-JnsJXc68.mjs, docker-compose.yml, hooks directory, and .map files
- grep for 'externalId|external_id' in standalone.mjs returned no matches, so no external ID references exist in that file
- memory_facet_tag tool is defined at line 1023 of standalone.mjs
- memory_facet_query tool is defined at lines 1054-1055, with description noting AND/OR facet tag logic, e.g. finding actions tagged priority:urgent AND team:backend

## Concepts
- agentmemory MCP server
- facet tags with AND/OR query logic
- tool registration in standalone build
- external ID mapping

## Files
- `~/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Extracted agentmemory API routes from dist bundle
description: grep on /Users/davec/MCP_Local/agentmemory/dist/index.mjs
resource: agentmemory://observation/obs_mthl70su_65ac2a817aab
tags: ["API endpoint discovery", "ES module bundle analysis", "route string extraction", "agentmemory", "commandrun"]
timestamp: 2026-08-31T18:43:42.407792+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

A terminal grep command extracted 40 unique agentmemory API route strings from the compiled ES module bundle at dist/index.mjs. The routes reveal the service surface area across memory lifecycle actions, branch/session management, checkpoints, compression pipelines, diagnostics, facets, and Claude bridge integration. This was a read-only discovery operation with no modifications made.

## Facts
- Command searched for unique "/agentmemory/..." route strings in dist/*.mjs using grep -o and sort -u
- Returned 40 unique route paths, all prefixed with "/agentmemory/"
- Route domains include actions, audit, auto-forget, branch, cascade-update, checkpoints, claude-bridge, commits, compress-file, config, consolidate, context, crystals, diagnostics, enrich, evict, evolve, export, facets, file-context, flow, forget, frontier, generate-rules
- Source file: /Users/davec/MCP_Local/agentmemory/dist/index.mjs
- Exit code 0, no errors

## Concepts
- API endpoint discovery
- ES module bundle analysis
- route string extraction
- agentmemory

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 5 · Confidence: 1_

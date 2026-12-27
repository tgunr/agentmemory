---
type: CommandRun
title: Extracted API route strings from src/triggers/api.ts
description: Ran grep in /opt/mcp/agentmemory to list unique /agentmemory/ route paths
resource: agentmemory://observation/obs_mxugnmt3_ddc06b30befb
tags: ["API route registration", "agent memory API surface", "route path extraction", "commandrun"]
timestamp: 2026-12-19T13:36:28.983786+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command searched src/triggers/api.ts for quoted route strings and backtick paths, returning 60 unique /agentmemory/ API endpoints. This maps the full API surface of the agent memory system, useful for understanding available triggers and route organization.

## Facts
- Working directory: /opt/mcp/agentmemory
- Source file: src/triggers/api.ts
- Command extracted 60 unique route path strings, all under /agentmemory/ prefix
- Route groups include: actions, audit, branch, capture, cascade-update, checkpoints, claude-bridge, commits, compress-file, compression, config, consolidate, context, crystals, diagnostics, enrich, evict, evolve, export, facets, file-context, flow, forget, frontier, generate-rules, governance, graph, health
- Command exited with code 0, duration 617ms, no error

## Concepts
- API route registration
- agent memory API surface
- route path extraction

## Files
- `/opt/mcp/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_

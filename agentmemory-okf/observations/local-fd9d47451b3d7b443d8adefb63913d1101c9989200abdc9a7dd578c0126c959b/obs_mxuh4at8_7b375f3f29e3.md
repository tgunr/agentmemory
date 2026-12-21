---
type: CommandRun
title: Check agentmemory service status via CLI
description: Health and configuration check of local agentmemory server
resource: agentmemory://observation/obs_mxuh4at8_7b375f3f29e3
tags: ["agentmemory CLI status", "service health check", "memory service monitoring", "local embeddings", "feature flags", "commandrun"]
timestamp: 2026-12-19T13:49:26.588801+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

The agentmemory CLI status command was executed against the local service and confirmed it is healthy and connected on port 3111 (viewer on 3113). It has 3400 stored memories but zero sessions/observations in the current run, with LLM provider, local 384-dim embeddings, and graph extraction, consolidation, auto-compress, and context injection all enabled.

## Facts
- Command: cd /opt/mcp/agentmemory && AGENTMEMORY_URL=http://127.0.0.1:3111 node dist/cli.mjs status
- Connected — agentmemory v0.9.33 at http://127.0.0.1:3111
- Health: healthy; Sessions: 0; Observations: 0; Memories: 3400
- Graph: unknown nodes, unknown edges; Circuit: closed
- Heap: 275 MB; Uptime: 212s; Viewer at http://127.0.0.1:3113
- Provider: llm; Embeddings: local (384 dims)
- Enabled flags: GRAPH_EXTRACTION_ENABLED, CONSOLIDATION_ENABLED, AGENTMEMORY_AUTO_COMPRESS, AGENTMEMORY_INJECT_CONTEXT
- Followup rate: 0/0 (0%) within 30s (directional)
- Exit code 0, duration 6040 ms, no error

## Concepts
- agentmemory CLI status
- service health check
- memory service monitoring
- local embeddings
- feature flags

## Files
- `/opt/mcp/agentmemory/dist/cli.mjs`

_Importance: 3 · Confidence: 1_

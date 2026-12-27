---
type: CommandRun
title: MCP agentmemory service restart durability test with search verification
description: Verified env config, restarted systemd user service, confirmed search returns results
resource: agentmemory://observation/obs_mxu420zr_b6f09e13a486
tags: ["systemctl --user service restart", "mcp-agentmemory", "EMBEDDING_PROVIDER configuration", "Bearer token API search", "commandrun"]
timestamp: 2026-12-19T07:43:45.543965+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A durability test restarted the mcp-agentmemory systemd user service and confirmed configuration persistence and search functionality afterward. The service started cleanly (rc=0, active), EMBEDDING_PROVIDER remained 'local' in both env and compose files, and a search request authenticated with AGENTMEMORY_SECRET returned 2 results, verifying the stack is operational post-restart.

## Facts
- Command ran for 68217 ms with exit code 0 and no error
- EMBEDDING_PROVIDER=local and OPENAI_EMBEDDING_MODEL=text-embedding-3-small in ~/.agentmemory/.env
- mcp-agentmemory.service stopped and started successfully via systemctl --user (start rc=0, status active)
- worker-compose.yaml contains EMBEDDING_PROVIDER: 'local'
- Search query "turboquant mlx model switch" with limit 2 returned 2 results via http://127.0.0.1:3111/agentmemory/search
- AGENTMEMORY_SECRET retrieved from /opt/mcp/agentmemory/data/compose/.agentmemory-filtered.env

## Concepts
- systemctl --user service restart
- mcp-agentmemory
- EMBEDDING_PROVIDER configuration
- Bearer token API search

## Files
- `/home/davec/.agentmemory/.env`
- `/opt/mcp/agentmemory/data/compose/worker-compose.yaml`
- `/opt/mcp/agentmemory/data/compose/.agentmemory-filtered.env`

_Importance: 5 · Confidence: 1_

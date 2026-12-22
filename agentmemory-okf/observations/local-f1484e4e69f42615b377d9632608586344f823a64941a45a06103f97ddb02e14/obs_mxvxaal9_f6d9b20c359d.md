---
type: CommandRun
title: Inspected ~/.agentmemory/ directory and Hermes config
description: Ran terminal commands via hermes_tools to list AgentMemory files, disk usage, and config references
resource: agentmemory://observation/obs_mxvxaal9_f6d9b20c359d
tags: ["AgentMemory", "Hermes MCP configuration", "directory inspection", "standalone.mjs", "commandrun"]
timestamp: 2026-12-20T14:09:46.268831+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The agent executed Python code using hermes_tools.terminal to inspect the AgentMemory installation: it listed ~/.agentmemory/, checked disk usage of subdirectories, listed ~/data/agentmemory/, and grepped ~/.hermes/config.yaml for agentmemory. The inspection revealed a large 9.2G logs directory, empty state databases, and Hermes MCP configuration pointing to a standalone.mjs server at http://10.1.2.1:3111.

## Facts
- `~/.agentmemory/` has 24 entries including `.env`, backups, logs (9.2G), images (648K), standalone.json (12K)
- `state_store.db` and `agentmemory.db` are 0 bytes (empty databases)
- `current-session` file is 38 bytes; PID files exist for iii-engine, iii, and worker
- Hermes config lines 460-465: agentmemory command at `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`, URL `http://10.1.2.1:3111`, secret via `${AGENTMEMORY_SECRET}`
- Hermes config lines 821 and 928 reference `agentmemory_observer` and a search/query description

## Concepts
- AgentMemory
- Hermes MCP configuration
- directory inspection
- standalone.mjs

## Files
- `/Users/davec/.agentmemory/`
- `~/.hermes/config.yaml`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 4 · Confidence: 1_

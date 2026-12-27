---
type: CommandRun
title: AgentMemory data path and state store inspection
description: Diagnostic shell check of agentmemory directories, code defaults, and service environment
resource: agentmemory://observation/obs_mxu8htse_557bf2774c4e
tags: ["agentmemory", "data directory configuration", "SQLite state store", "environment variables", "MCP server", "commandrun"]
timestamp: 2026-12-19T09:48:01.166135+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

The command inspected the local agentmemory installation to determine which data directory and state store are in use. It found a large ~/agentmemory directory, an unset default dataDir by the targeted code grep, and a newer /alpha/data/agentmemory/state_store.db than the bundled /opt path. The service environment points to /home/davec/data/agentmemory on localhost:3111 with Redis on localhost:6379.

## Facts
- /home/davec/agentmemory is 656M and contains agentmemory.code-workspace, AGENTS.md, assets, benchmark, CHANGELOG.md, CODE_OF_CONDUCT.md, CONTRIBUTING.md, and data.
- A grep of /opt/mcp/agentmemory/dist/cli.mjs for default dataDir patterns AGENTMEMORY_DATA_DIR || or dataDir = returned no matches.
- /alpha/data/agentmemory/state_store.db is newer, dated Dec 19 03:47, than /opt/mcp/agentmemory/data/state_store.db, dated Dec 18 02:26.
- /opt/mcp/agentmemory/agentmemory.env sets AGENTMEMORY_URL=http://localhost:3111, AGENTMEMORY_DATA_DIR=/home/davec/data/agentmemory, REDIS_URL=redis://localhost:6379, PORT=3111, and AGENTMEMORY_REST_HOST=0.0.0.0; AGENTMEMORY_SECRET was present but redacted.

## Concepts
- agentmemory
- data directory configuration
- SQLite state store
- environment variables
- MCP server

## Files
- `/home/davec/agentmemory`
- `/opt/mcp/agentmemory/dist/cli.mjs`
- `/alpha/data/agentmemory/state_store.db`
- `/opt/mcp/agentmemory/data/state_store.db`
- `/opt/mcp/agentmemory/agentmemory.env`

_Importance: 5 · Confidence: 1_

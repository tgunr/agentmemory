---
type: CommandRun
title: AgentMemory standalone MCP server v0.9.27 started successfully
description: execute_code via hermes_tools terminal launched standalone.mjs and verified Hermes config references
resource: agentmemory://observation/obs_mxvy72dn_be083aa4c4e0
tags: ["MCP server", "AgentMemory", "standalone.mjs", "hermes config", "Node.js", "commandrun"]
timestamp: 2026-12-20T14:35:15.275824+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

The execute_code tool launched the AgentMemory standalone MCP server using Node v26.13.1, which started successfully (EXIT:0). Hermes configuration across the default profile and ten named profiles all point to the standalone.mjs entrypoint, confirming the MCP server is integrated into the local Hermes agent setup.

## Facts
- [@agentmemory/mcp] Standalone MCP server v0.9.27 starting... printed, EXIT:0
- Node v26.13.1 used; nvm also has v20.19.1 at /Users/davec/.nvm/versions/node/v20.19.1/bin/node
- AGENTMEMORY_URL=http://10.1.2.1:3111 with AGENTMEMORY_SECRET sourced from ~/.agentmemory/.env
- Hermes config files reference command: /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- Configs affected: ~/.hermes/config.yaml and profiles ctc, default, desktop, develop, documents, free, mini, systems
- Original command targeted /Volumes/AI/agentmemory/dist/standalone.mjs but configs point to /Users/davec/MCP_Local path

## Concepts
- MCP server
- AgentMemory
- standalone.mjs
- hermes config
- Node.js

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/*/config.yaml`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_

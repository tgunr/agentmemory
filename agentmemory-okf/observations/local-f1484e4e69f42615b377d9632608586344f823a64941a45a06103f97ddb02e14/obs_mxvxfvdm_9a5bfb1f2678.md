---
type: discovery
title: AgentMemory credentials and URL found in Hermes config
description: grep of ~/.hermes/profiles/develop revealed AgentMemory env vars
resource: agentmemory://observation/obs_mxvxfvdm_9a5bfb1f2678
tags: ["AgentMemory configuration", "Hermes profile config", "environment variables", "MCP plugin", "discovery"]
timestamp: 2026-12-20T14:14:06.486781+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed grep to locate AGENTMEMORY_URL and AGENTMEMORY_SECRET in the Hermes develop profile. Discovered the AgentMemory service URL (http://10.1.2.1:3111) and a secret placeholder in both the global and profile-specific config.yaml files, plus references in session dumps and plugin catalog cache. This reveals where AgentMemory credentials are stored for the local Hermes agent.

## Facts
- AGENTMEMORY_URL = http://10.1.2.1:3111 in ~/.hermes/config.yaml:465 and ~/.hermes/profiles/develop/config.yaml:456
- AGENTMEMORY_SECRET referenced as ${AGENTMEMORY_SECRET} in ~/.hermes/config.yaml:464 and ~/.hermes/profiles/develop/config.yaml:455
- AgentMemory plugin command: /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- Matches also found in session request dump JSON and cache/plugin-catalog.json
- Binary state.db in develop profile matched the grep pattern
- Develop profile directory contains config.yaml, .env, logs, memories, cache, hooks, cron subdirectories

## Concepts
- AgentMemory configuration
- Hermes profile config
- environment variables
- MCP plugin

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/develop/state.db`

_Importance: 5 · Confidence: 1_

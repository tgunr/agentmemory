---
type: CommandRun
title: Agentmemory MCP configs and listening ports inspected
description: Terminal query of hermes configs and TCP listeners for agentmemory/iii
resource: agentmemory://observation/obs_mtajatbe_506fc4c89d2c
tags: ["MCP server configuration", "hermes profiles", "agentmemory", "TCP listening ports", "commandrun"]
timestamp: 2026-08-26T20:16:16.872059+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 5
confidence: 1
---
# Summary

An inspection command was run to verify agentmemory-related TCP listeners and MCP server configuration across the hermes config set. The iii process occupies ports 3111, 3112, and 49134, while a node process occupies 3113. Every hermes profile config references the same standalone.mjs entrypoint for agentmemory with enabled=true, and no duplicate MCP key for agentmemory exists elsewhere.

## Facts
- Process 'iii' (PID 52322) listens on localhost:3111, localhost:3112, and *:49134
- Process 'node' (PID 76123) listens on localhost:3113
- agentmemory MCP server command is /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs across all configs
- agentmemory is enabled in default config and profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- No second MCP server key referencing agentmemory path was found beyond the 'agentmemory:' key
- Config files checked: /Users/davec/.hermes/config.yaml and all profile config.yaml files under /Users/davec/.hermes/profiles/

## Concepts
- MCP server configuration
- hermes profiles
- agentmemory
- TCP listening ports

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_

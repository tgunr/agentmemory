---
type: discovery
title: Search for agentmemory configuration
description: Locating and inspecting agentmemory settings in Hermes profiles
resource: agentmemory://observation/obs_mthim5qd_9250a87007c0
tags: ["agentmemory", "MCP (Model Context Protocol)", "configuration management", "Hermes profiles", "discovery"]
timestamp: 2026-08-31T17:31:29.793815+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

The user searched for all occurrences of 'agentmemory' within Hermes profile configuration files. This revealed that agentmemory is a configured component across several profiles, with specific execution details found in the default profile.

## Facts
- agentmemory is configured in multiple Hermes profiles: ai, cc, default, develop, ollama, personal, ranch, shop, and systems.
- In the default profile, agentmemory is enabled and uses a standalone mjs command.
- agentmemory command path: /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- agentmemory environment variables include AGENTMEMORY_URL (http://localhost:3111) and AGENTMEMORY_SECRET.

## Concepts
- agentmemory
- MCP (Model Context Protocol)
- configuration management
- Hermes profiles

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_

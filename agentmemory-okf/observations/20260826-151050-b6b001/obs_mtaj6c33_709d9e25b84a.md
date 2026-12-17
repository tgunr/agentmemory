---
type: discovery
title: Hermes and Agentmemory Configuration Discovery
description: Locating configuration files and environment variables for Hermes profiles and Agentmemory MCP
resource: agentmemory://observation/obs_mtaj6c33_709d9e25b84a
tags: ["MCP (Model Context Protocol)", "configuration profiles", "environment variables", "agentmemory", "hermes config", "discovery"]
timestamp: 2026-08-26T20:12:47.914618+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 5
confidence: 1
---
# Summary

The agent searched for Hermes configuration files and agentmemory environment variables to understand the system's setup. It identified the structure of Hermes profiles and the specific data directory used by the agentmemory service.

## Facts
- Hermes configuration files exist in multiple profiles: personal, develop, ranch, shop, default, ai, cc, ollama, and systems.
- Agentmemory data directory is set to /Users/davec/data/agentmemory via AGENTMEMORY_DATA_DIR.
- Agentmemory-mcp configuration uses environment variables for settings like AGENTMEMORY_DROP_STALE_INDEX and AGENTMEMORY_URL.
- A reference to agentmemory-service-config.md was found in the hermes-workspace-context profile.

## Concepts
- MCP (Model Context Protocol)
- configuration profiles
- environment variables
- agentmemory
- hermes config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_

---
type: Search
title: Search for tui_gateway references and terminal configuration
description: Investigating terminal environment variable mapping and tui_gateway integration
resource: agentmemory://observation/obs_mtk353iz_5a59b54dc77d
tags: ["environment variable mapping", "tui_gateway", "terminal configuration", "JSON serialization", "container orchestration", "search"]
timestamp: 2026-09-02T12:41:38.070973+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

The agent searched for usages of 'tui_gateway.entry' to understand its role in the system and inspected the terminal configuration logic. It identified how terminal settings are mapped to environment variables for subprocesses or containers.

## Facts
- tui_gateway.entry is referenced in main.py, mcp_startup.py, and web_server.py
- TERMINAL_CONFIG_ENV_MAP maps configuration keys to environment variable names (e.g., 'docker_image' to 'TERMINAL_DOCKER_IMAGE')
- The mapping includes settings for modal, singularity, daytona, vercel, ssh, and docker environments
- Complex types (list, dict) in terminal configuration are serialized to JSON strings via _terminal_env_value

## Concepts
- environment variable mapping
- tui_gateway
- terminal configuration
- JSON serialization
- container orchestration

## Files
- `~/.hermes/hermes-agent/hermes_cli/main.py`
- `~/.hermes/hermes-agent/hermes_cli/mcp_startup.py`
- `~/.hermes/hermes-agent/hermes_cli/web_server.py`
- `~/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_

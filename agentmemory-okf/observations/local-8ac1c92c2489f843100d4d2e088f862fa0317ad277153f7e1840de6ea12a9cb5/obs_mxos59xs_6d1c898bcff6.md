---
type: CommandRun
title: Search for OpenWarp configuration references
description: Investigating environment and tool configurations for OpenWarp
resource: agentmemory://observation/obs_mxos59xs_6d1c898bcff6
tags: ["configuration discovery", "environment variables", "grep search", "commandrun"]
timestamp: 2026-12-15T14:11:30.832830+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 3
confidence: 1
---
# Summary

The agent executed a series of grep commands to locate where 'sources/OpenWarp' might be defined in Git, Hermes, or Warp configurations. The search returned no hits in the specified configuration files, suggesting the path is not configured via these standard mechanisms.

## Facts
- Searched .git/config and .git/info for 'sources/OpenWarp'
- Searched hermes/config.yaml and profiles for 'sources/OpenWarp'
- Searched warp settings (~/.warp/settings.toml, ~/.warp/mcp.json) for volume or source definitions
- No matches were found in hermes or warp configuration files

## Concepts
- configuration discovery
- environment variables
- grep search

## Files
- `~/work/OpenWarp/.git/config`
- `~/.hermes/config.yaml`
- `~/.warp/settings.toml`
- `~/.warp/mcp.json`

_Importance: 3 · Confidence: 1_

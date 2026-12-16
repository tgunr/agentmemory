---
type: discovery
title: Hermes configuration probe
description: Searching for turboquant and API endpoint configurations
resource: agentmemory://observation/obs_mtbene6i_81eff020944e
tags: ["configuration management", "local LLM API", "profile-based configuration", "turboquant", "discovery"]
timestamp: 2026-08-27T10:53:51.879692+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 5
confidence: 1
---
# Summary

The user performed a grep search across global and profile-specific Hermes configurations. This identified the active provider (turboquant), the local API endpoint, and the model paths used by various profiles.

## Facts
- Global config at ~/.hermes/config.yaml sets provider to 'turboquant'
- Base API URL is http://127.0.0.1:8000/v1
- Models are located in /Users/davec/MCP_Local/turboquant-mlx-work/
- Profiles (ai, cc, default) use tq_switch.sh for model switching
- Configured models include Qwen3 8B, 14B, and 27B variants

## Concepts
- configuration management
- local LLM API
- profile-based configuration
- turboquant

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_

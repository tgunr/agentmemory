---
type: Search
title: Search for port 8080 and 8083 references
description: Scanning configuration files and scripts for local API endpoints
resource: agentmemory://observation/obs_mt929fvn_2aa0481de41a
tags: ["local API endpoints", "profile configuration", "port mapping", "base_url", "search"]
timestamp: 2026-08-25T19:31:33.150064+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 4
confidence: 1
---
# Summary

The search identified where specific local ports (8080 and 8083) are used across Hermes configurations and local profile wiring scripts. This confirms the mapping between model profiles and their respective local API endpoints.

## Facts
- http://127.0.0.1:8080/v1 is used in .hermes/config.yaml and .hermes/profiles/ollama/config.yaml
- http://127.0.0.1:8083/v1 is used in .hermes/profiles/develop/config.yaml
- wire_profiles.py maps 'develop' to port 8083 (Qwen3.8-27B TQ4) and 'ollama' to port 8080 (Qwen2.5-14B-Instruct TQ4)

## Concepts
- local API endpoints
- profile configuration
- port mapping
- base_url

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`

_Importance: 4 · Confidence: 1_

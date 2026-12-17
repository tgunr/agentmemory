---
type: CommandRun
title: Search for agentmemory provider configurations
description: Investigating memory provider settings and environment variables
resource: agentmemory://observation/obs_mtbk94pa_f3e8521d3e89
tags: ["agentmemory provider", "profile configuration", "environment variables", "container memory limits", "commandrun"]
timestamp: 2026-08-27T13:30:44.106523+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

The command searched for all instances of 'agentmemory' or 'memory:' within the Hermes configuration files and profiles. This confirmed that the agentmemory provider is widely used across almost all existing profiles and identified the specific executable path being used.

## Facts
- Multiple profiles (ai, cc, default, develop, ollama, personal, ranch, shop, systems) use 'agentmemory' as the memory provider.
- The agentmemory command path is consistently '/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs' across all profiles.
- The 'FAL_KEY' environment variable is not set in the current shell environment.
- Container memory is set to 5120 across various profile configs.

## Concepts
- agentmemory provider
- profile configuration
- environment variables
- container memory limits

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_

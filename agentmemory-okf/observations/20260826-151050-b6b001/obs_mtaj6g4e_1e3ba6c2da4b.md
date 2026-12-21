---
type: CommandRun
title: agentmemory provider configured across Hermes configs
description: grep of agentmemory references in Hermes configuration files
resource: agentmemory://observation/obs_mtaj6g4e_1e3ba6c2da4b
tags: ["agentmemory", "MCP provider configuration", "Hermes config", "agentmemory_observer", "commandrun"]
timestamp: 2026-08-26T20:12:53.148350+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 5
confidence: 1
---
# Summary

A grep search revealed that agentmemory is configured as an MCP provider in both the global Hermes config and the ai profile, with the provider binary at /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs and agentmemory_observer as an observer. All profile directories under /Users/davec/.hermes/profiles contain agentmemory references, indicating agentmemory is the default memory backend across all Hermes profiles.

## Facts
- Global config /Users/davec/.hermes/config.yaml sets provider: agentmemory at line 487
- Global config defines agentmemory command at line 813: /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- Agentmemory_observer registered at line 1101 in global config
- AI profile config /Users/davec/.hermes/profiles/ai/config.yaml sets provider: agentmemory at line 116
- AI profile defines agentmemory command at line 261 and observer at line 236
- agentmemory found in all 9 profile configs: ai, cc, default, develop, ollama, personal, ranch, shop, systems

## Concepts
- agentmemory
- MCP provider configuration
- Hermes config
- agentmemory_observer

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 5 · Confidence: 1_

---
type: Search
title: Search config.yaml for memory providers
description: Checking memory configuration and provider settings in .hermes/config.yaml
resource: agentmemory://observation/obs_mtbk93g5_fe1ef93de2fc
tags: ["memory provider", "agentmemory", "MCP", "configuration management", "search"]
timestamp: 2026-08-27T13:30:42.482351+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

The search identified the active memory provider configuration within the Hermes config file. This confirms that the agent is using a local agentmemory implementation via a standalone MCP module.

## Facts
- Found 7 matches in /Users/davec/.hermes/config.yaml
- The memory provider is set to 'agentmemory' on line 490
- agentmemory command is set to /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- container_memory is configured to 5120
- agentmemory_observer is listed under basic-memory

## Concepts
- memory provider
- agentmemory
- MCP
- configuration management

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_

---
type: discovery
title: Memory plugin inventory shows agentmemory missing
description: Ran terminal command to list plugins under ~/.hermes/hermes-agent/plugins/memory/
resource: agentmemory://observation/obs_mtbk7gkb_71ab090726f8
tags: ["memory plugins", "agent memory", "plugin discovery", "discovery"]
timestamp: 2026-08-27T13:29:26.168862+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

The command listed available memory plugins in ~/.hermes/hermes-agent/plugins/memory/, confirmed the agentmemory plugin directory is absent, and verified that AGENTMEMORY_SECRET exists in ~/.hermes/.env. This matters because agentmemory is expected but missing despite the secret being configured.

## Facts
- Available memory plugins: __init__.py, __pycache__, byterover, config_schema.py, hindsight, holographic, honcho, mem0, openviking, query_rewrite.py, retaindb, supermemory
- agentmemory plugin directory is NOT present under ~/.hermes/hermes-agent/plugins/memory/
- AGENTMEMORY_SECRET is present in ~/.hermes/.env (grep count: 1)

## Concepts
- memory plugins
- agent memory
- plugin discovery

## Files
- `~/.hermes/hermes-agent/plugins/memory/`
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_

---
type: discovery
title: No agentmemory memory-provider integration found in hermes-agent
description: Searched for agentmemory entry points, plugin dirs, and provider name references
resource: agentmemory://observation/obs_mtbkker7_9a08b61cf1e8
tags: ["memory provider plugin architecture", "hermes-agent memory providers", "discovery"]
timestamp: 2026-08-27T13:39:30.351764+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

Investigation confirmed that agentmemory is not currently integrated as a memory provider in hermes-agent. There is no entry point registration, no plugin directory, and the only recognized provider name in the codebase is "honcho". This suggests agentmemory support would need to be built from scratch.

## Facts
- Command ran from /Users/davec/.hermes/hermes-agent with exit code 0
- No matches for "memory_providers" or "hermes_agent" in agentmemory package.json or plugin JSON files
- No plugins/memory/agentmemory directory exists
- plugins/memory/__init__.py only references "honcho" as a known provider name (lines 649 and 765)
- No references to "agentmemory" or "mem0" found in plugins/memory/__init__.py

## Concepts
- memory provider plugin architecture
- hermes-agent memory providers

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/memory/__init__.py`
- `/Users/davec/MCP_Local/agentmemory/package.json`

_Importance: 5 · Confidence: 1_

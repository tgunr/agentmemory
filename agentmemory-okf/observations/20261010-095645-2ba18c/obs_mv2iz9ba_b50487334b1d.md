---
type: Search
title: Context engine plugin routing discovered across codebase
description: search_files for engine_name and context engine patterns in hermes-agent
resource: agentmemory://observation/obs_mv2iz9ba_b50487334b1d
tags: ["context engine plugin discovery", "engine_name routing", "context-engine tool injection", "hermes-agent plugin system", "search"]
timestamp: 2026-10-10T15:04:32.990838+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A code search revealed how context engines are discovered, named, and routed through the Hermes agent codebase. The plugin system in plugins/context_engine/__init__.py loads engines by name and registers slash commands prefixed with context-engine:{name}. Tool injection in mcp_tool_agent.py stages and publishes engine routing names, while conversation_compression.py and tool_executor.py consume the active engine name for compression decisions and tool dispatch gating.

## Facts
- Searched *.py files in /Users/davec/.hermes/hermes-agent for patterns: def get_engine, engine_name, context.*engine.*name, engine.*=.*compaction, engine.*=.*\"compaction\"
- Found 30 total matches grouped across 4 files
- plugins/context_engine/__init__.py defines load_context_engine(name: str) -> Optional[\"ContextEngine\"] at line 60 and registers commands with \"plugin\": f\"context-engine:{self._engine_name}\" at line 123
- tools/mcp_tool_agent.py manages staged_engine_names set and publishes context-engine routing names atomically with snapshots (lines 67-323)
- agent/conversation_compression.py reads engine_name from agent.context_compressor.name at line 2980 for memory context unsupported engine tracking
- agent/tool_executor.py checks if function_name is in agent._context_engine_tool_names at line 1675

## Concepts
- context engine plugin discovery
- engine_name routing
- context-engine tool injection
- hermes-agent plugin system

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/context_engine/__init__.py`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_tool_agent.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/agent/tool_executor.py`

_Importance: 5 · Confidence: 1_

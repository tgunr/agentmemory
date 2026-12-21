---
type: Search
title: ContextCompressor usage locations across Hermes agent
description: grep for ContextCompressor instantiation and context_length parameters
resource: agentmemory://observation/obs_mvw8bm7b_f5d149d1b912
tags: ["ContextCompressor", "context_length parameter", "agent initialization", "search"]
timestamp: 2026-10-31T09:59:19.073639+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

Searched the Hermes agent codebase for ContextCompressor usage patterns. Found the class definition in context_compressor.py, instantiation in agent_init.py where it is assigned to agent.context_compressor, and context_length parameter passing in chat_completion_helpers.py, context_file_sources.py, and system_prompt.py. This maps the compression engine wiring across initialization and context-handling modules.

## Facts
- agent/agent_init.py line 1900: agent.context_compressor = ContextCompressor( ...)
- agent/agent_init.py line 1876: agent.context_compressor = _selected_engine
- agent/context_compressor.py line 2149: class ContextCompressor( definition
- agent/chat_completion_helpers.py line 1386: context_length=ctx_len.context_length if ctx_len else None
- agent/context_file_sources.py line 110: context_length=ctx_len if isinstance(ctx_len, int) else None
- agent/system_prompt.py line 729: context_length=ctx_len passed as parameter

## Concepts
- ContextCompressor
- context_length parameter
- agent initialization

## Files
- `agent/agent_init.py`
- `agent/context_compressor.py`
- `agent/chat_completion_helpers.py`
- `agent/context_file_sources.py`
- `agent/system_prompt.py`

_Importance: 5 · Confidence: 1_

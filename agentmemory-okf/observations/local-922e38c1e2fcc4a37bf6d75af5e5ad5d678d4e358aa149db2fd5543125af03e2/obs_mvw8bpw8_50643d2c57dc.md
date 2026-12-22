---
type: FileRead
title: Read context engine and context length logic from agent_init.py
description: Lines 1780-1935 of agent/agent_init.py via sed
resource: agentmemory://observation/obs_mvw8bpw8_50643d2c57dc
tags: ["context engine selection", "context length configuration", "plugin cloning per agent", "LM Studio runtime context", "ContextCompressor fallback", "fileread"]
timestamp: 2026-10-31T09:59:23.861003+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

Read a section of agent/agent_init.py showing context length resolution and context engine selection logic. The code handles custom provider context lengths, LM Studio runtime context verification, plugin-based context engines with per-agent cloning for isolation, and fallback to the built-in ContextCompressor. This matters for understanding how context budgets and engines are configured and isolated across agents.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/agent/agent_init.py
- Code persists _config_context_length on agent after custom_providers branch for switch_model/fallback per-model overrides
- _select_context_engine() reads context.engine config; returns None for built-in ContextCompressor or when safe_worker_enabled()
- Context engines load from plugins/context_engine/ or hermes_cli.plugins get_plugin_context_engine()
- Plugin engines are cloned per-agent via clone_for_agent() to prevent child update_model() from mutating parent state (issue #42449)
- Uncopyable engine state (locks, DB connections) should override clone_for_agent() or __deepcopy__ to copy only mutable budget state
- Failed clone falls back to built-in compressor with accurate message, not "not found"
- LM Studio runtime context length is loaded via _ensure_lmstudio_runtime_loaded() and combined with configured context for _effective_context_length
- _compressor_max_tokens() uses agent.max_tokens or native-Gemini adapter default when unset

## Concepts
- context engine selection
- context length configuration
- plugin cloning per agent
- LM Studio runtime context
- ContextCompressor fallback

## Files
- `agent/agent_init.py`

_Importance: 4 · Confidence: 1_

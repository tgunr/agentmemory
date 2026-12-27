---
type: Search
title: Found context engine compaction references across 16 files
description: Search for compaction-v2, compaction_v2, load_context_engine patterns in Python files
resource: agentmemory://observation/obs_mv2izlap_9e2c6ea95ef3
tags: ["context engine compaction", "load_context_engine", "automatic_compaction_status_message", "コンテキストエンジン圧縮", "search"]
timestamp: 2026-10-10T15:04:48.522334+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A code search revealed the architecture for context engine compaction: plugins/context_engine/__init__.py exposes load_context_engine, agent_init.py loads the selected engine at runtime, and multiple agent modules import automatic_compaction_status_message and sanitize_memory_context from agent.context_engine. Test files mock load_context_engine and reference the "compaction-v2" engine name, indicating compaction is an active, tested feature.

## Facts
- plugins/context_engine/__init__.py line 60 defines load_context_engine(name: str) -> Optional["ContextEngine"]
- agent/agent_init.py line 1908-1909 calls load_context_engine(_engine_name) to select engine
- agent/turn_preflight.py, agent/conversation_compression.py, agent/turn_context_compaction.py import automatic_compaction_status_message from agent.context_engine
- agent/conversation_compression.py also imports sanitize_memory_context from agent.context_engine
- Tests reference context engine "compaction-v2" and mock load_context_engine with return_value=None or engine
- Total count: 16 matches across production and test files

## Concepts
- context engine compaction
- load_context_engine
- automatic_compaction_status_message
- コンテキストエンジン圧縮

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/context_engine/__init__.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_init.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_preflight.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_context_compaction.py`

_Importance: 5 · Confidence: 1_

---
type: FileRead
title: Read agent/memory_manager.py header and schema normalization logic
description: /Users/davec/.hermes/hermes-agent/agent/memory_manager.py
resource: agentmemory://observation/obs_mtbk6j1j_96ce1b4a3b72
tags: ["MemoryManager", "memory provider orchestration", "tool schema normalization", "fileread"]
timestamp: 2026-08-27T13:28:42.724532+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

Read the top of memory_manager.py, revealing the MemoryManager architecture that centralizes memory provider delegation in run_agent.py. The file enforces a single-external-provider limit and includes normalize_tool_schema() to safely handle both bare and already-wrapped OpenAI tool schemas, avoiding nameless-tool rejection by strict LLM providers.

## Facts
- MemoryManager is the single integration point in run_agent.py that orchestrates registered memory providers.
- Only ONE external plugin provider may be registered at a time; a second registration is rejected with a warning to prevent tool schema bloat and conflicting backends.
- Usage pattern: add_provider(), build_system_prompt(), prefetch_all(), sync_all(), queue_prefetch_all().
- normalize_tool_schema() unwraps OpenAI-wrapped tool entries and returns None for schemas without a resolvable name, preventing HTTP 400 errors from strict providers like DeepSeek (#47707).
- Constants: _SYNC_DRAIN_TIMEOUT_S = 5.0, _EXTERNAL_PREFETCH_TIMEOUT_S = 8.0; legacy pre-compress API version defaults to 1.
- Imports MemoryProvider and PRE_COMPRESS_CHECKPOINT_API_VERSION from agent.memory_provider.

## Concepts
- MemoryManager
- memory provider orchestration
- tool schema normalization

## Files
- `/Users/davec/.hermes/hermes-agent/agent/memory_manager.py`

_Importance: 5 · Confidence: 1_

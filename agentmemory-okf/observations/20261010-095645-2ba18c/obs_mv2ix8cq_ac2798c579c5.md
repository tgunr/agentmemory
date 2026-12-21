---
type: Search
title: Found context_engine compaction references across 7 files
description: Searched *.py for context engine compaction patterns in hermes-agent
resource: agentmemory://observation/obs_mv2ix8cq_ac2798c579c5
tags: ["context_engine", "automatic_compaction_status_message", "compaction", "memory compression", "Python imports", "search"]
timestamp: 2026-10-10T15:02:58.438788+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 4
confidence: 1
---
# Summary

A code search across the hermes-agent Python codebase found 7 references to context_engine compaction functionality. The core definition lives in agent/context_engine.py with automatic_compaction_status_message, which is imported by three agent modules (turn_preflight, conversation_compression, turn_context_compaction). Tests reference compaction behavior and a compaction-v2 context engine parameter.

## Facts
- Total count: 7 matches found
- agent/context_engine.py line 33 defines automatic_compaction_status_message(engine: Any, *, phase: str, default_message: str, **context: Any) -> str | None
- agent/turn_preflight.py line 16 imports automatic_compaction_status_message
- agent/conversation_compression.py line 32 imports automatic_compaction_status_message and sanitize_memory_context
- agent/turn_context_compaction.py line 17 imports automatic_compaction_status_message
- tests/hermes_cli/test_web_routers_destructive_profile_scope.py line 339 references "context_engine": "compaction-v2"

## Concepts
- context_engine
- automatic_compaction_status_message
- compaction
- memory compression
- Python imports

## Files
- `/Users/davec/.hermes/hermes-agent/agent/context_engine.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_preflight.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_context_compaction.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_compression_last_assistant_anchor.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_web_routers_destructive_profile_scope.py`

_Importance: 4 · Confidence: 1_

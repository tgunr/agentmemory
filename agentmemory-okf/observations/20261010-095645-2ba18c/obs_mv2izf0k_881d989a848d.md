---
type: Search
title: Found compaction-v2 references across agent codebase
description: Search for compaction/context_engine patterns in *.py files under hermes-agent
resource: agentmemory://observation/obs_mv2izf0k_881d989a848d
tags: ["compaction-v2 context engine", "automatic_compaction_status_message", "context_engine configuration", "search"]
timestamp: 2026-10-10T15:04:40.380930+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 4
confidence: 1
---
# Summary

A content search for compaction-related terms found that three agent modules import compaction status/sanitization functions from agent.context_engine, while one test verifies compaction-v2 is stored as the context engine configuration. This establishes compaction-v2 as an active context engine option integrated into turn preflight, conversation compression, and turn context compaction flows.

## Facts
- Search found 5 total matches across 4 Python files
- turn_preflight.py imports automatic_compaction_status_message from agent.context_engine
- conversation_compression.py imports automatic_compaction_status_message and sanitize_memory_context from agent.context_engine
- turn_context_compaction.py imports automatic_compaction_status_message from agent.context_engine
- test_web_routers_destructive_profile_scope.py uses context_engine: "compaction-v2" in a JSON payload and asserts the config stores {"engine": "compaction-v2"}

## Concepts
- compaction-v2 context engine
- automatic_compaction_status_message
- context_engine configuration

## Files
- `/Users/davec/.hermes/hermes-agent/agent/turn_preflight.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_context_compaction.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_web_routers_destructive_profile_scope.py`

_Importance: 4 · Confidence: 1_

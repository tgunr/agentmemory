---
type: Search
title: Context engine compaction references found across 5 files
description: Search for compaction-related imports and compaction-v2 config in Python files
resource: agentmemory://observation/obs_mv2iz9ct_f9db730dac3a
tags: ["context_engine compaction", "automatic_compaction_status_message", "compaction-v2", "search"]
timestamp: 2026-10-10T15:04:33.049311+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 4
confidence: 1
---
# Summary

A content search across Python files in /Users/davec/.hermes/hermes-agent found compaction-related references. Three agent files import automatic_compaction_status_message from agent.context_engine, while one test file references context_engine set to "compaction-v2" in configuration assertions. This indicates compaction is integrated into turn preflight, conversation compression, and turn context compaction modules.

## Facts
- 5 total matches found across 4 files matching compaction/context_engine patterns
- turn_preflight.py line 16 imports automatic_compaction_status_message from agent.context_engine
- conversation_compression.py line 32 imports automatic_compaction_status_message and sanitize_memory_context from agent.context_engine
- turn_context_compaction.py line 17 imports automatic_compaction_status_message from agent.context_engine
- test_web_routers_destructive_profile_scope.py lines 339-342 reference context_engine "compaction-v2" config

## Concepts
- context_engine compaction
- automatic_compaction_status_message
- compaction-v2

## Files
- `/Users/davec/.hermes/hermes-agent/agent/turn_preflight.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_context_compaction.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_web_routers_destructive_profile_scope.py`

_Importance: 4 · Confidence: 1_

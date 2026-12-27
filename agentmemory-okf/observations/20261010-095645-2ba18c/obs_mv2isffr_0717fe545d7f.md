---
type: Search
title: Search found truncation and state-char patterns across agent code
description: Searched *.py for pattern 8000|state.*char|char.*state|truncat in agent directory
resource: agentmemory://observation/obs_mv2isffr_0717fe545d7f
tags: ["truncation handling", "context window management", "input text truncation", "recover from truncation", "search"]
timestamp: 2026-10-10T14:59:14.339921+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A content search for truncation-related patterns (8000, state/char, truncat) across the agent Python files surfaced 30 matches in 8 files. The results cluster around input/output truncation handling, context window management, and recovery from truncated responses, particularly in native_compaction.py, turn_response_check.py, and turn_preflight.py. This indicates the codebase has active logic for managing token/character limits and recovering from model-side truncation.

## Facts
- Search matched 30 results across 8 Python files in /Users/davec/.hermes/hermes-agent/agent
- native_compaction.py defines _truncate_input_text_parts at line 205 and uses it at lines 255, 350, 356 for head-truncation of input text parts
- agent_init.py line 1559 references proactive_prune_min_result_chars defaulting to 8000
- turn_response_check.py imports recover_from_truncation and handle_content_policy_refusal from agent.turn_truncation, with extensive truncated_response_parts handling at lines 39-187
- gemini_native_adapter.py lines 41 and 491 discuss native API low internal default truncation of output
- turn_preflight.py lines 68 and 201 warn about llama.cpp silently truncating oversized retries

## Concepts
- truncation handling
- context window management
- input text truncation
- recover from truncation

## Files
- `/Users/davec/.hermes/hermes-agent/agent/native_compaction.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_response_check.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_preflight.py`
- `/Users/davec/.hermes/hermes-agent/agent/gemini_native_adapter.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_init.py`
- `/Users/davec/.hermes/hermes-agent/agent/secret_scope.py`
- `/Users/davec/.hermes/hermes-agent/agent/initiate_setup_facts.py`
- `/Users/davec/.hermes/hermes-agent/agent/model_metadata.py`

_Importance: 5 · Confidence: 1_

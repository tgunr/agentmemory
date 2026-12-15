---
type: Search
title: Search for final_response usage in agent directory
description: Investigating how final responses are handled across agent components
resource: agentmemory://observation/obs_mto5ozq2_73c521db84a4
tags: ["turn management", "context compression", "handoff mechanism", "final_response", "search"]
timestamp: 2026-09-05T09:04:10.197697+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 5
confidence: 1
---
# Summary

A codebase search was performed to locate all occurrences of 'final_response' within the agent directory. This revealed that 'final_response' is a core data structure used to signal turn exits, handle compression timeouts, and return final assistant messages across various orchestration modules.

## Facts
- The term 'final_response' is pervasive across the agent codebase.
- Files involved include turn_preflight.py, curator.py, side_question.py, turn_facade.py, conversation_loop.py, and turn_truncation.py.
- Specific logic exists for compression timeouts (_COMPRESSION_TIMEOUT_FINAL_RESPONSE) and handoff skips (_HANDOFF_SKIP_FINAL_RESPONSE).
- conversation_loop.py manages the orchestration of final_response, including error handling and partial results.

## Concepts
- turn management
- context compression
- handoff mechanism
- final_response

## Files
- `/Users/davec/.hermes/hermes-agent/agent/turn_preflight.py`
- `/Users/davec/.hermes/hermes-agent/agent/curator.py`
- `/Users/davec/.hermes/hermes-agent/agent/side_question.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_facade.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_loop.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_truncation.py`

_Importance: 5 · Confidence: 1_

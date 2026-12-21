---
type: Search
title: Search for system prompt persistence in Hermes Python code
description: Scanned .py files in /Users/davec/.hermes/hermes-agent for build_system_prompt, system_prompt, and prompt_builder
resource: agentmemory://observation/obs_mto5obg2_aa392a5c214f
tags: ["system prompt persistence", "SQLite schema and foreign keys", "SHA-256 content hashing", "unreferenced prompt cleanup", "context compression", "cached snapshot header", "search"]
timestamp: 2026-09-05T09:03:38.734766+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 2
confidence: 1
---
# Summary

The search found system prompt persistence and compression plumbing across the Hermes agent codebase. Prompts are stored in SQLite with hashes and cleaned up when unreferenced, while turn preflight preserves the active system prompt through context compression. This is relevant to understanding prompt lifecycle and cached snapshot behavior.

## Facts
- Search pattern build_system_prompt|system_prompt|prompt_builder matched 30 results across .py files under /Users/davec/.hermes/hermes-agent with a limit of 30.
- hermes_state_common.py defines a system_prompts SQLite table at line 274, includes system_prompt and system_prompt_hash fields around lines 292-293, has a sessions foreign key to system_prompts(hash) at line 339, and creates index idx_sessions_system_prompt_hash at lines 524-525.
- hermes_state.py defines _store_system_prompt at line 377, which returns None for None input, computes a SHA-256 UTF-8 hex digest, inserts or ignores into system_prompts(hash, prompt), and _delete_unreferenced_system_prompts at line 388 deletes system_prompts rows not referenced by sessions.system_prompt_hash.
- hermes_state.py around lines 397-400 restores a stored _system_prompt_resolved value into data["system_prompt"] during deserialization.
- hermes_state_usage.py lines 90-105 note that system_prompt is used so the cached snapshot header is rebuilt, sets system_prompt and system_prompt_hash to NULL, and calls _delete_unreferenced_system_prompts(conn).
- hermes_state_maintenance.py invokes _delete_unreferenced_system_prompts(conn) at lines 100 and 291.
- agent/turn_preflight.py carries active_system_prompt through context compression, calls agent._compress_context at line 144, and passes active_system_prompt or an empty string into compression around line 260.

## Concepts
- system prompt persistence
- SQLite schema and foreign keys
- SHA-256 content hashing
- unreferenced prompt cleanup
- context compression
- cached snapshot header

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_common.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_usage.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_maintenance.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_preflight.py`

_Importance: 2 · Confidence: 1_

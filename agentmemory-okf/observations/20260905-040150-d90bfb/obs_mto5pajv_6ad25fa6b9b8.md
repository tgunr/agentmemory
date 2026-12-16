---
type: Search
title: Search for system prompt construction logic
description: Searching for functions responsible for assembling system prompts
resource: agentmemory://observation/obs_mto5pajv_6ad25fa6b9b8
tags: ["system prompt construction", "agent orchestration", "prompt engineering", "search"]
timestamp: 2026-09-05T09:04:24.230470+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 5
confidence: 1
---
# Summary

Searched the codebase for patterns related to system prompt assembly to identify where agent instructions are generated. Found the primary logic in the agent directory and several test mocks/overrides.

## Facts
- Found 12 matches across multiple files
- Core implementation identified in agent/system_prompt.py and agent/memory_manager.py
- Functions include build_system_prompt, build_system_prompt_parts, and various _build_system_prompt overrides in tests

## Concepts
- system prompt construction
- agent orchestration
- prompt engineering

## Files
- `/Users/davec/.hermes/hermes-agent/agent/system_prompt.py`
- `/Users/davec/.hermes/hermes-agent/agent/memory_manager.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_tui_gateway_server.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_memory_boundary_commit.py`
- `/Users/davec/.hermes/hermes-agent/tests/run_agent/test_codex_app_server_compaction.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_codex_hygiene_compaction.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_compression_attempt_telemetry.py`

_Importance: 5 · Confidence: 1_

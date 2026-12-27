---
type: Search
title: Search found prompt builder, provider classes, and state persistence patterns
description: Searched agent Python files for build_system_prompt, MEMORY.md, user_profile, provider classes, jsonl, state.db
resource: agentmemory://observation/obs_mtbk6op8_6690df530ccc
tags: ["Provider abstract base classes", "state.db persistence", "JSONL trace files", "MEMORY.md user profile", "build_system_prompt", "search"]
timestamp: 2026-08-27T13:28:50.057862+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

A file search across the Hermes agent directory located the system prompt builder in memory_manager.py, abstract provider base classes for web search, terminal environment, memory, and video generation, plus state persistence via state.db and JSONL trace files in moa_trace.py. User profile and MEMORY.md bindings are managed in background_review.py and conversation_compression.py, revealing the agent's memory architecture and provider plugin pattern.

## Facts
- build_system_prompt defined in memory_manager.py at line 525
- WebSearchProvider abstract class in web_search_provider.py at line 89
- TerminalEnvironmentProvider abstract class in terminal_env_provider.py at line 72
- MemoryProvider abstract class in memory_provider.py at line 110
- VideoGenProvider abstract class in video_gen_provider.py at line 75
- moa_trace.py writes .jsonl trace files to hermes-traces directory keyed by session_id
- state.db referenced in native_compaction.py, conversation_compression.py, background_review.py, and insights.py
- _user_profile_enabled referenced in conversation_compression.py (line 229) and background_review.py (line 1327)
- MEMORY.md / USER.md state rebinding referenced in background_review.py at line 1236

## Concepts
- Provider abstract base classes
- state.db persistence
- JSONL trace files
- MEMORY.md user profile
- build_system_prompt

## Files
- `/Users/davec/.hermes/hermes-agent/agent/memory_manager.py`
- `/Users/davec/.hermes/hermes-agent/agent/web_search_provider.py`
- `/Users/davec/.hermes/hermes-agent/agent/terminal_env_provider.py`
- `/Users/davec/.hermes/hermes-agent/agent/memory_provider.py`
- `/Users/davec/.hermes/hermes-agent/agent/video_gen_provider.py`
- `/Users/davec/.hermes/hermes-agent/agent/moa_trace.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/agent/background_review.py`
- `/Users/davec/.hermes/hermes-agent/agent/native_compaction.py`
- `/Users/davec/.hermes/hermes-agent/agent/insights.py`

_Importance: 4 · Confidence: 1_

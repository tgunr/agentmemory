---
type: Search
title: Found memory provider references in agent codebase
description: Searched Python files for add_provider, MemoryManager, external provider patterns
resource: agentmemory://observation/obs_mtbk6p86_bf06ed5e04ff
tags: ["MemoryManager", "add_provider", "external memory provider", "builtin provider", "search"]
timestamp: 2026-08-27T13:28:50.739772+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

Searched the agent codebase for memory provider patterns and found relevant code in conversation_compression.py and memory_manager.py. The memory manager enforces a single external provider constraint and orchestrates built-in plus at most one external provider. This establishes the memory provider architecture used by the agent.

## Facts
- Search matched 15 results across 2 files: conversation_compression.py and memory_manager.py
- memory_manager.py line 11 initializes self._memory_manager = MemoryManager()
- memory_manager.py line 13 calls self._memory_manager.add_provider(plugin_provider)
- memory_manager.py line 443 defines add_provider(self, provider: MemoryProvider) method
- Only ONE external (non-builtin) provider is allowed at a time; a second is rejected with a warning
- memory_manager.py line 413 tracks _has_external: bool flag for non-builtin provider registration
- conversation_compression.py line 3024 notifies external memory provider before compression discards context

## Concepts
- MemoryManager
- add_provider
- external memory provider
- builtin provider

## Files
- `/Users/davec/.hermes/hermes-agent/agent/memory_manager.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`

_Importance: 5 · Confidence: 1_

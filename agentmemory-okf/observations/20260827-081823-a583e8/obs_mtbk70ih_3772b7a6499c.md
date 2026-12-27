---
type: FileRead
title: Read memory_manager.py provider orchestration logic
description: Lines 404+ of Hermes agent memory manager showing builtin + external provider registration
resource: agentmemory://observation/obs_mtbk70ih_3772b7a6499c
tags: ["memory provider orchestration", "builtin/external provider pattern", "background ThreadPoolExecutor sync/prefetch", "shutdown drain and abandoned writes", "tool name reservation / dispatch hijacking prevention", "fileread"]
timestamp: 2026-08-27T13:29:05.366331+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

Read a section of memory_manager.py revealing the provider registration and orchestration design. The manager enforces a single external provider alongside the builtin, reserves core tool names to prevent dispatch hijacking, and manages background sync/prefetch with a bounded shutdown drain. This is core architectural context for how memory providers are wired into the agent.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/agent/memory_manager.py
- Class orchestrates one builtin provider plus at most one external (non-builtin) provider
- Builtin provider is always registered first; failures in one provider never block the other
- add_provider() rejects a second external provider with a logger.warning and returns early
- Core tool names (e.g. clarify, delegate_task) are reserved; providers cannot shadow built-in tools
- Uses a lazily-created ThreadPoolExecutor for background sync/prefetch, one worker per manager
- Shutdown drain tracks abandoned writes and prefetches via _background_futures and _shutdown_drain_state
- external_prefetch_timeout is validated to be positive, defaults to _EXTERNAL_PREFETCH_TIMEOUT_S

## Concepts
- memory provider orchestration
- builtin/external provider pattern
- background ThreadPoolExecutor sync/prefetch
- shutdown drain and abandoned writes
- tool name reservation / dispatch hijacking prevention

## Files
- `/Users/davec/.hermes/hermes-agent/agent/memory_manager.py`

_Importance: 5 · Confidence: 1_

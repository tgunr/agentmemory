---
type: Search
title: MemoryProvider class and usage found across 9 Python files
description: Searched *.py in /Users/davec/.hermes/hermes-agent for agentmemory|class MemoryProvider|memory_provider
resource: agentmemory://observation/obs_mtbk65hd_daa686edc558
tags: ["MemoryProvider", "memory provider", "shutdown_memory_provider", "inject_memory_provider_tools", "search"]
timestamp: 2026-08-27T13:28:25.149379+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A code search located the MemoryProvider ABC definition and its integrations across the codebase. The provider lifecycle (injection, exposure of tools, idempotent shutdown) is wired through acp_adapter, cli, gateway, run_agent, and agent modules, indicating a centralized memory provider pattern used for agent memory compression and tool exposure.

## Facts
- class MemoryProvider(ABC) defined at agent/memory_provider.py line 110
- inject_memory_provider_tools imported and called in acp_adapter/server.py lines 1165, 1181, 2350, 2366
- shutdown_memory_provider defined in run_agent.py line 4425 with idempotency guard via _memory_provider_shutdown flag
- shutdown_memory_provider called from cli.py (lines 1238, 1265, 1271), background_review.py (lines 1573, 1649), gateway/run.py (lines 11312-11345)
- PRE_COMPRESS_CHECKPOINT_API_VERSION imported from agent.memory_provider in conversation_compression.py line 74 and memory_manager.py line 36
- memory_provider_tools_enabled and memory_provider_tools_exposed functions defined in agent/memory_manager.py lines 87 and 114

## Concepts
- MemoryProvider
- memory provider
- shutdown_memory_provider
- inject_memory_provider_tools

## Files
- `/Users/davec/.hermes/hermes-agent/agent/memory_provider.py`
- `/Users/davec/.hermes/hermes-agent/agent/memory_manager.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/agent/background_review.py`
- `/Users/davec/.hermes/hermes-agent/acp_adapter/server.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/run_agent.py`

_Importance: 5 · Confidence: 1_

---
type: Search
title: Tool schema discovery and memory provider integration
description: Search of Python files in the Hermes agent repository for tool schema retrieval patterns.
resource: agentmemory://observation/obs_mto5olqu_5ab50234272a
tags: ["Python tool schema registry", "memory provider schema integration", "function calling schemas", "schema sanitization", "search"]
timestamp: 2026-09-05T09:03:52.083931+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 6
confidence: 1
---
# Summary

The search mapped how the Hermes agent discovers built-in tools and distributes tool schemas to model calls and memory providers. It shows a shared registry and discovery path plus provider-level schema collection with sanitization and failure tolerance. This is useful for tracing function-calling schema construction and provider compatibility.

## Facts
- The search matched 30 results across multiple Python files under /Users/davec/.hermes/hermes-agent.
- model_tools.py imports discover_builtin_tools, registry, check_fn_cache_scope, and tool_error from tools.registry, calls discover_builtin_tools() at line 147, and sanitizes filtered tools with tools.schema_sanitizer.sanitize_tool_schemas at lines 459-460.
- Memory providers expose tool schemas through get_tool_schemas; memory_manager.py line 143 uses getattr(memory_manager, "get_all_tool_schemas", None), line 353 calls provider.get_tool_schemas(), line 372 logs the provider name and schema count, and lines 546-566 collect all provider schemas while catching get_tool_schemas() failures as warnings.
- agent_init.py line 1951 iterates over agent.context_compressor.get_tool_schemas(), while context_engine.py line 203 also defines get_tool_schemas.
- cua_backend_session.py maintains a _tool_schemas dictionary, resets capabilities, schemas, and capability version together, and looks up schemas per tool.
- Memory plugins including honcho, mem0, byterover, holographic, openviking, retaindb, and supermemory implement get_tool_schemas; honcho imports ALL_TOOL_SCHEMAS from plugins.memory.honcho.tool_schemas.
- tests/test_toolsets.py calls discover_builtin_tools() and registry at lines 249-250.

## Concepts
- Python tool schema registry
- memory provider schema integration
- function calling schemas
- schema sanitization

## Files
- `/Users/davec/.hermes/hermes-agent/model_tools.py`
- `/Users/davec/.hermes/hermes-agent/agent/memory_provider.py`
- `/Users/davec/.hermes/hermes-agent/agent/memory_manager.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_init.py`
- `/Users/davec/.hermes/hermes-agent/agent/context_engine.py`
- `/Users/davec/.hermes/hermes-agent/tools/computer_use/cua_backend_session.py`
- `/Users/davec/.hermes/hermes-agent/plugins/memory/supermemory/__init__.py`
- `/Users/davec/.hermes/hermes-agent/plugins/memory/mem0/__init__.py`
- `/Users/davec/.hermes/hermes-agent/plugins/memory/byterover/__init__.py`
- `/Users/davec/.hermes/hermes-agent/plugins/memory/honcho/__init__.py`
- `/Users/davec/.hermes/hermes-agent/plugins/memory/honcho/tool_schemas.py`
- `/Users/davec/.hermes/hermes-agent/plugins/memory/holographic/__init__.py`
- `/Users/davec/.hermes/hermes-agent/plugins/memory/openviking/__init__.py`
- `/Users/davec/.hermes/hermes-agent/plugins/memory/retaindb/__init__.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_toolsets.py`

_Importance: 6 · Confidence: 1_

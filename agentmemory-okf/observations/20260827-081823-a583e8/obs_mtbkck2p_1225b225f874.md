---
type: FileRead
title: Read memory provider loader implementation
description: Lines 322-391 of plugins/memory/__init__.py
resource: agentmemory://observation/obs_mtbkck2p_1225b225f874
tags: ["memory provider loading", "plugin entrypoints", "Python package plugins", "skill registration", "fileread"]
timestamp: 2026-08-27T13:33:23.998458+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 2
confidence: 1
---
# Summary

The tool read the memory provider loader section of the Hermes agent memory plugin package. The code shows how providers are discovered and instantiated from bundled directories, user plugins, or entry points, with skill registration controlled by the active-provider check. This matters for understanding provider selection and side effects in the memory system.

## Facts
- load_memory_provider accepts a provider name and optional keyword register_skills; when register_skills is omitted it is set to whether the name equals the active memory provider.
- Skills register only when the provider name is the configured active provider unless register_skills is passed explicitly, avoiding registry side effects while inspecting inactive providers.
- It checks bundled provider directories, user-installed plugins under $HERMES_HOME/plugins, and pip entry points, with bundled providers taking precedence on name collisions.
- If no provider directory or entry point is found, or loading fails, it logs a warning or debug message and returns None; if a provider object is absent it also returns None.
- The entry-point loader imports MemoryProvider from agent.memory_provider, accepts either an instance or a subclass that can be instantiated, and supports register(collector) through _ProviderCollector when the loaded object has register.
- The read covered lines 322-391 of a 778-line, 30385-byte file and was truncated; continuation offset is 392.

## Concepts
- memory provider loading
- plugin entrypoints
- Python package plugins
- skill registration

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/memory/__init__.py`

_Importance: 2 · Confidence: 1_

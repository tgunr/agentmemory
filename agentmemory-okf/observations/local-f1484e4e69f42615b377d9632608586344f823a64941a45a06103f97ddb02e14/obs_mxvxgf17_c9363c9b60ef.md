---
type: CommandRun
title: Listed function definitions in agentmemory plugin __init__.py
description: grep for def and _api in ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py
resource: agentmemory://observation/obs_mxvxgf17_c9363c9b60ef
tags: ["Python plugin architecture", "Function introspection", "agent memory plugin", "HTTP API helper", "commandrun"]
timestamp: 2026-12-20T14:14:31.962245+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

A terminal grep command was run to enumerate all function definitions in the agentmemory plugin's __init__.py. The output reveals the plugin's structure, including an _api HTTP helper at line 185, a register entry point at line 645, and class methods for memory write, session sync, and turn handling. This provides a map of the plugin's API surface for further development or debugging.

## Facts
- File: ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py
- _api helper defined at line 185: _api(base, path, body=None, method="POST", secret=None) -> dict
- register(ctx: Any) -> None defined at line 645 as plugin entry point
- Class methods include on_memory_write, sync_turn, on_session_end, on_pre_compress, prefetch, queue_prefetch
- Helper functions include _resolve_project (line 28), _repository_root (line 52), _is_loopback (line 100), _validate_url (line 109), _usable_secret (line 123)

## Concepts
- Python plugin architecture
- Function introspection
- agent memory plugin
- HTTP API helper

## Files
- `~/.hermes/profiles/develop/plugins/agentmemory/__init__.py`

_Importance: 3 · Confidence: 1_

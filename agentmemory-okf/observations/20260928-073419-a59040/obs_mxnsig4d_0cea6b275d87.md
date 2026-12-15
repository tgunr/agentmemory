---
type: CommandRun
title: Search for agent CWD resolution logic
description: grep implementation of resolve_agent_cwd in runtime_cwd.py
resource: agentmemory://observation/obs_mxnsig4d_0cea6b275d87
tags: ["working directory resolution", "cwd discovery", "path management", "commandrun"]
timestamp: 2026-12-14T21:33:59.197013+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The agent searched the hermes-agent codebase to understand how the current working directory is resolved. It identified two key functions: resolve_agent_cwd for general agent operations and resolve_context_cwd for context-file discovery.

## Facts
- resolve_agent_cwd returns the configured CWD or os.getcwd() if no config is present.
- resolve_context_cwd handles CWD for context-file discovery and supports session overrides.
- The implementation uses _resolve_configured_cwd as the underlying mechanism.

## Concepts
- working directory resolution
- cwd discovery
- path management

## Files
- `agent/runtime_cwd.py`

_Importance: 5 · Confidence: 1_

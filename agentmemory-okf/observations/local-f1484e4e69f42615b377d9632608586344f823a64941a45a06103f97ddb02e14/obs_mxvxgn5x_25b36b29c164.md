---
type: FileRead
title: Read agentmemory plugin session management code
description: Lines 495-545 of ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py
resource: agentmemory://observation/obs_mxvxgn5x_25b36b29c164
tags: ["session management", "context propagation", "conversation turn synchronization", "memory plugin", "fileread"]
timestamp: 2026-12-20T14:14:42.499506+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

The agent read source code from the Hermes agent memory plugin to understand session lifecycle and turn synchronization. The code shows how conversation turns are observed, sessions are ended/switched, and context is prefetched before context compression, all serialized behind a write lock.

## Facts
- Read lines 495-545 from ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py
- sync_turn sends conversation observations to Hermes via POST observe with tool_name "conversation
- on_session_end calls session/end API and tracks ended session IDs in self._ended set
- on_session_switch ends current session, updates session_id/cwd/project, then starts new session
- on_pre_compress joins content from last 5 messages and prefetches context before compression
- All mutating methods are protected by self._write_lock for thread safety

## Concepts
- session management
- context propagation
- conversation turn synchronization
- memory plugin

## Files
- `~/.hermes/profiles/develop/plugins/agentmemory/__init__.py`

_Importance: 5 · Confidence: 1_

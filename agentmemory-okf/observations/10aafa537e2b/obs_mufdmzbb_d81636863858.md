---
type: Search
title: Search for HERMES_SESSION_PLATFORM usage in gateway/
description: grep across Python files in ~/.hermes/hermes-agent/gateway/
resource: agentmemory://observation/obs_mufdmzbb_d81636863858
tags: ["session context", "environment variables", "TTS platform-aware path", "search"]
timestamp: 2026-09-24T10:16:20.034630+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 0.9
---
# Summary

Searched the gateway package for all references to HERMES_SESSION_PLATFORM to understand where session platform is read and cleared. Key usages are in session_context.py (resolution logic) and base.py (TTS-related contextvar handling and cleanup).

## Facts
- Found in gateway/session_context.py:41 (env var list), line 182 (comment about non-human chat channels), line 194 (platform = os.getenv or get_session_env)
- Found in gateway/platforms/base.py:203 (docstring about contextvar before TTS block), line 4046 (logged/never raised, platform-aware path, HERMES_SESSION_PLATFORM cleared)

## Concepts
- session context
- environment variables
- TTS platform-aware path

## Files
- `gateway/session_context.py`
- `gateway/platforms/base.py`

_Importance: 3 · Confidence: 0.9_

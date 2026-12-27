---
type: FileRead
title: Read browser session management code
description: Lines 280-350 of browser_tool_session.py
resource: agentmemory://observation/obs_mudtowvh_8037d398513a
tags: ["browser session management", "CDP provider override", "thread-safe session registry", "session health and expiry checks", "fileread"]
timestamp: 2026-09-23T08:10:11.691118+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 3
confidence: 1
---
# Summary

Read lines 280-350 of browser_tool_session.py, revealing the core browser session lifecycle logic including session creation precedence (CDP, local sidecar, cloud, local) and session retrieval with health/expiry checks. This matters because it shows how browser sessions are managed across different provider modes with thread-safe registration and cleanup.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tools/browser_tool_session.py
- Function _create_session_for_key implements precedence: CDP override > hybrid local sidecar > cloud > local
- Function _get_session_info handles session retrieval, health checks, expiry, and thread-safe session registration
- Sessions are stored in _bt._active_sessions dict protected by _bt._cleanup_lock
- CDP supervisor is lazily started idempotently after session creation

## Concepts
- browser session management
- CDP provider override
- thread-safe session registry
- session health and expiry checks

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_tool_session.py`

_Importance: 3 · Confidence: 1_

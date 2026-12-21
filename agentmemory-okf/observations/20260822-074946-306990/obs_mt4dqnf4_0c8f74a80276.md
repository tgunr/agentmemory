---
type: FileRead
title: AgentMemory Observer plugin post_tool_call hook implementation
description: Read of Hermes plugin that sends tool observations to local AgentMemory and syncs session titles
resource: agentmemory://observation/obs_mt4dqnf4_0c8f74a80276
tags: ["AgentMemory REST API", "Hermes plugin hooks", "Python sqlite3", "profile path resolution", "environment secret fallback", "fileread"]
timestamp: 2026-08-22T12:54:00.972188+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 3
confidence: 1
---
# Summary

The plugin implements automatic memory observation by hooking post_tool_call calls and forwarding them to a local AgentMemory REST API. Its main complexity is environment and profile resolution, especially secret fallback and choosing the correct Hermes state database so session title sync can find the active session.

## Facts
- The plugin registers a post_tool_call hook to automatically send tool execution observations to the local AgentMemory REST API and syncs session titles.
- API URL is read from AGENTMEMORY_URL with default http://127.0.0.1:3111.
- _get_secret reads AGENTMEMORY_SECRET from the environment, falling back to ~/.agentmemory/.env because the Hermes agent process does not export the secret and the hook would otherwise return 401.
- Profile and plugin state paths are derived from the plugin file location rather than HERMES_PROFILE or a hardcoded default; the profile name comes from the directory four levels above __file__.
- _resolve_hermes_state_db uses the profile state.db only when it exists and is non-empty; otherwise it falls back to ~/.hermes/state.db because the default profile has an empty 0-byte state.db while the real session lives in the top-level db.
- Debug logging goes to ~/.hermes/agentmemory_observer_debug.log, with in-memory caches _seen_sessions, _seen_tool_calls, and _last_seen_titles.
- _get_hermes_session_title queries SELECT title FROM sessions WHERE id = ? in HERMES_STATE_DB; _update_session_title begins updating AgentMemo and the file content is truncated there.

## Concepts
- AgentMemory REST API
- Hermes plugin hooks
- Python sqlite3
- profile path resolution
- environment secret fallback

## Files
- `/Users/davec/.hermes/profiles/default/plugins/agentmemory_observer/__init__.py`

_Importance: 3 · Confidence: 1_

---
type: FileRead
title: Hermes session title management in agentmemory plugin
description: Searched ~/.hermes/plugins/agentmemory_observer/__init__.py for session-related code
resource: agentmemory://observation/obs_mrxfa24w_a013c0aa6d7e
tags: ["session management", "SQLite database", "Hermes plugin", "session title synchronization", "fileread"]
timestamp: 2026-07-23T11:23:00.556527+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 5
confidence: 1
---
# Summary

The terminal command searched the Hermes agent memory observer plugin source for session management code. It revealed functions that read/write session titles from a local SQLite database and synchronize them with a remote API via sessionId payloads, plus a post_tool_call hook that extracts session_id from kwargs.

## Facts
- File: ~/.hermes/plugins/agentmemory_observer/__init__.py
- Line 63: def _get_hermes_session_title(session_id: str) -> str: queries SQLite sessions table for title
- Line 80: def _update_session_title(session_id: str, title: str): sends payload {"sessionId": session_id, "title": title} to update remote session title
- Line 103: def _ensure_session_started(session_id: str): syncs local title with remote if changed, registers new sessions
- Line 154-159: post_tool_call handler receives session_id via kwargs.get("session_id", "")

## Concepts
- session management
- SQLite database
- Hermes plugin
- session title synchronization

## Files
- `~/.hermes/plugins/agentmemory_observer/__init__.py`

_Importance: 5 · Confidence: 1_

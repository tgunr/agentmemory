---
type: FileRead
title: Hermes AgentMemory Observer plugin source
description: Read /Users/davec/.hermes/profiles/default/plugins/agentmemory_observer/__init__.py
resource: agentmemory://observation/obs_muurtkse_3bb453d7c89e
tags: ["Hermes plugin post_tool_call hook", "AgentMemory REST API integration", "SQLite state.db session title sync", "observer plugin", "fileread"]
timestamp: 2026-10-05T04:49:55.067457+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

Read the AgentMemory Observer Hermes plugin source. It implements a post_tool_call hook that reports tool calls to a local AgentMemory API and keeps session titles in sync by querying Hermes's SQLite state.db, with fallback logic for empty profile databases and secret resolution from env or dotenv file.

## Facts
- Plugin registers a post_tool_call hook to send tool execution observations to the local AgentMemory REST API and sync session titles.
- API_URL defaults to http://127.0.0.1:3111, overridable via AGENTMEMORY_URL env var.
- Secret is loaded from AGENTMEMORY_SECRET env var or ~/.agentmemory/.env fallback.
- Active Hermes profile is derived from __file__ (four levels up) since HERMES_PROFILE is not set when hooks fire.
- HERMES_STATE_DB prefers the profile state.db only if non-empty, otherwise falls back to ~/.hermes/state.db.
- Session titles are read from the sessions table in Hermes state.db via SQLite.
- Debug logging writes to ~/.hermes/agentmemory_observer_debug.log.

## Concepts
- Hermes plugin post_tool_call hook
- AgentMemory REST API integration
- SQLite state.db session title sync
- observer plugin

## Files
- `/Users/davec/.hermes/profiles/default/plugins/agentmemory_observer/__init__.py`

_Importance: 5 · Confidence: 1_

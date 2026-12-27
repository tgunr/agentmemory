---
type: Search
title: Found session.foreign RPC method implementations across tui_gateway
description: grep for "session.foreign" in Python files under hermes-agent/tui_gateway
resource: agentmemory://observation/obs_mvuh6b4y_0d085d72ed39
tags: ["session.foreign RPC methods", "methods_session_foreign module", "tui_gateway", "search"]
timestamp: 2026-10-30T04:31:35.647438+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

A grep search located all references to session.foreign RPC methods in the hermes-agent codebase. The foreign session functionality (browsing/importing Claude Code / Codex histories) is implemented across methods_session_foreign.py, its contract definitions, server.py registration, and a WebSocket legacy fallback. This maps the surface area for foreign session history operations.

## Facts
- session.foreign.list, session.foreign.preview, session.foreign.import are registered as RPC methods
- Method definitions live in tui_gateway/methods_session_foreign.py with decorators @method("session.foreign.list"), @method("session.foreign.preview"), @method("session.foreign.import")
- Method contract types are defined in tui_gateway/contracts/profiles_vault_complete_foreign_subagents.py around lines 562-631
- tui_gateway/server.py imports methods_session_foreign module and registers the session.foreign.* methods (lines 181, 2169, 2185)
- tui_gateway/ws_legacy_fallback.py also references session.foreign.list/preview/import (line 35)

## Concepts
- session.foreign RPC methods
- methods_session_foreign module
- tui_gateway

## Files
- `tui_gateway/methods_session_foreign.py`
- `tui_gateway/contracts/profiles_vault_complete_foreign_subagents.py`
- `tui_gateway/server.py`
- `tui_gateway/ws_legacy_fallback.py`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Located _session_source function in session_workdir.py
description: grep search within tui_gateway package for session source logic
resource: agentmemory://observation/obs_muokgqv4_9c97ea4f6ef1
tags: ["session source resolution", "desktop 源头source", "workspace directory registration", "commandrun"]
timestamp: 2026-09-30T20:37:22.046302+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

An execute_code command searched the Hermes agent codebase for session source resolution logic. It found `_session_source` in session_workdir.py which reads a session's "source" field and delegates to `_resolve_session_platform()` as fallback, plus adjacent `_register_session_cwd` logic for workspace directory propagation across runtime restarts.

## Facts
- Function `_session_source(session: dict | None) -> str` defined at line 336 of `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`
- It extracts `source` from session dict and falls back to `_resolve_session_platform()` if empty or missing
- Function `_register_session_cwd(session)` defined at line 341, handles workspace moves for lazy/restarted runtimes without reinitializing memory providers
- Search executed via `execute_code` tool using subprocess grep on the hermes-agent codebase

## Concepts
- session source resolution
- desktop 源头source
- workspace directory registration

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 5 · Confidence: 1_

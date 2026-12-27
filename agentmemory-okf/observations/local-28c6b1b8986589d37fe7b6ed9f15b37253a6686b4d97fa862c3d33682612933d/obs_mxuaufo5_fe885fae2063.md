---
type: CommandRun
title: Inspected _prepare_session_chat in API server
description: grep output from ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxuaufo5_fe885fae2063
tags: ["API server session chat handling", "Runtime model lock persistence", "Python async request handlers", "commandrun"]
timestamp: 2026-12-19T10:53:48.629512+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

The agent inspected the _prepare_session_chat method to understand how session chat requests are validated, routed, and how model locks are persisted. The function serves as a shared prelude for both chat and chat/stream endpoints, orchestrating session validation, runtime request computation, and lock persistence before delegating to _run_agent.

## Facts
- Command ran in /home/davec/.hermes/hermes-agent with exit_code 0 and duration 105ms
- Function _prepare_session_chat starts at line 2715 in gateway/platforms/api_server.py
- It is a shared prelude for /api/sessions/{id}/chat[/stream] endpoints
- Handles session key header validation, session lookup, JSON body parsing, user message extraction, system prompt validation, runtime lock error checking, and runtime lock persistence
- When lock_active is True, sets route, session_model=None, requested={}, agent_overrides={}, and maps model/provider keys
- Task ID: 6e4e76fb-812b-40d9-81bf-159287c396ea

## Concepts
- API server session chat handling
- Runtime model lock persistence
- Python async request handlers

## Files
- `gateway/platforms/api_server.py`
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 4 · Confidence: 1_

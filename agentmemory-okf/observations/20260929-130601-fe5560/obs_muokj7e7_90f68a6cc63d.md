---
type: Search
title: Found bang gating helpers in methods_prompt.py
description: grep located _BANG_DISALLOWED_CLIENTS and _bang_allowed_for_client at lines 15-21
resource: agentmemory://observation/obs_muokj7e7_90f68a6cc63d
tags: ["bang gating", "method permissions", "security gate removal", "Python frozenset env config", "search"]
timestamp: 2026-09-30T20:39:16.780358+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A code search located the bang-gating logic in methods_prompt.py. The module defines a disallowed-clients frozenset from an environment variable and a helper that checks whether a surface is allowed. A comment notes the plan to always allow bangs and remove these now-unused gate helpers.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Line 15: _BANG_DISALLOWED_CLIENTS = frozenset built from HERMES_BANG_DISALLOWED_CLIENTS env var
- Line 19: def _bang_allowed_for_client(params: dict) -> bool
- Line 21: return surface not in _BANG_DISALLOWED_CLIENTS
- Comment indicates intent to simplify: bang always allowed now (user waived security), remove unused gate helpers

## Concepts
- bang gating
- method permissions
- security gate removal
- Python frozenset env config

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_

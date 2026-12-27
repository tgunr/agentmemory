---
type: FileRead
title: Read session_context.py tail (reset vars, messaging surfaces, delivery helpers)
description: /Users/davec/.hermes/hermes-agent/gateway/session_context.py lines 160-224
resource: agentmemory://observation/obs_mufdniuv_f3d01202109b
tags: ["ContextVar session state", "async delivery gating", "messaging surface classification", "fileread"]
timestamp: 2026-09-24T10:16:45.361827+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Read the latter portion of gateway/session_context.py covering session variable reset, legacy env lookup, messaging-surface classification, and async/history delivery gating helpers used by the agent's context propagation.

## Facts
- reset_session_vars() sets all _VAR_MAP vars plus _SESSION_ASYNC_DELIVERY and _SESSION_HISTORY_DELIVERY to _UNSET, and calls _runtime_cwd("clear_session_cwd")
- get_session_env(name, default) returns ContextVar value if set (even ""), else os.getenv, else default
- NON_MESSAGING_SESSION_SURFACES frozenset includes "", api_server, cli, codex, desktop, gateway, kanban, local, msgraph_webhook, tool, tui, webhook
- session_is_messaging_surface() checks HERMES_PLATFORM then HERMES_SESSION_PLATFORM/HERMES_SESSION_SOURCE; unrecognized identity counts as messaging (default-deny)
- declare_stateless_channel() sets _SESSION_ASYNC_DELIVERY=False without latching _session_context_engaged
- async_delivery_supported() returns False if HERMES_KANBAN_TASK set; otherwise True if _UNSET else bool(value)
- session_history_delivery_supported() returns True only if _SESSION_HISTORY_DELIVERY == "1" (fail-closed)

## Concepts
- ContextVar session state
- async delivery gating
- messaging surface classification

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/session_context.py`

_Importance: 3 · Confidence: 1_

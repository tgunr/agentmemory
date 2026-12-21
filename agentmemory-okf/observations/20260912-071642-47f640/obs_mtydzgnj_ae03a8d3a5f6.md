---
type: FileRead
title: Session lifecycle module: active-session slot leases
description: Read of tui_gateway/session_lifecycle.py covering leases, lifecycle hooks, and reap scheduling
resource: agentmemory://observation/obs_mtydzgnj_ae03a8d3a5f6
tags: ["session lifecycle", "active session lease", "fail-closed error handling", "WS orphan reap", "transport-scoped close", "method_ctx.bind_module", "hermes_cli lifecycle hooks", "cross-process registry contention", "fileread"]
timestamp: 2026-09-12T12:53:57.386043+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

The read examined the TUI session lifecycle module that manages per-session leases and lifecycle events. It documents fail-closed ownership claims and the deliberate choice not to claim slots for session create/resume, plus retry behavior for contended registry writes. These details are relevant to understanding session exclusivity and lifecycle teardown behavior in the Hermes agent.

## Facts
- The module implements session lifecycle: active-session slot leases, finalize/teardown/close, turn interrupt, WS-orphan reap scheduling, and transport-scoped close.
- Function bodies are rebound onto server.py globals at install time via method_ctx.bind_module, so they reference server.py globals bare.
- _claim_active_session_slot calls try_acquire_active_session from hermes_cli.active_sessions with session_id=session_key, surface, config=_load_cfg(), registry_home=profile_home, metadata={"live_session_id": live_session_id}, and track_liveness only when the lowercased surface equals "desktop".
- Claim failures fail CLOSED by returning (None, "Hermes could not safely reserve this session. Try again."), because an errored claim has not proven the session unowned; proceeding without a lease risks the silent double-writer hole flagged in the #94595 review blocker 2.
- _ensure_active_session_slot claims the cap slot on the first real turn and returns None when OK; session.create/resume deliberately do not claim, avoiding invisible slots that could starve the messaging gateway sharing the cap.
- _lease_retry retries fn up to attempts times with 50ms*n backoff for cross-process registry write contention, returning the last exception when every try fails or None otherwise.
- _AUTOMATIC_SESSION_END_REASONS is a frozenset containing ws_orphan_reap, ws_disconnect, idle_timeout, lru_evict, and tui_shutdown.
- _notify_session_boundary fires lifecycle hooks with CLI parity by importing hermes_cli.lifecycle.finalize_session and invoke_hook and suppressing exceptions; on_session_finalize calls finalize_session, other event types call invoke_hook.

## Concepts
- session lifecycle
- active session lease
- fail-closed error handling
- WS orphan reap
- transport-scoped close
- method_ctx.bind_module
- hermes_cli lifecycle hooks
- cross-process registry contention

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_lifecycle.py`

_Importance: 2 · Confidence: 1_

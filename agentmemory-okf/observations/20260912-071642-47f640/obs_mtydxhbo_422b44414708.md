---
type: FileRead
title: Read active_sessions.py session lease module
description: Hermes CLI active chat session registry
resource: agentmemory://observation/obs_mtydxhbo_422b44414708
tags: ["active session registry", "concurrent session limits", "cross-process session leasing", "fileread"]
timestamp: 2026-09-12T12:52:24.921156+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Read the active_sessions.py module which implements cross-process active chat session leasing for the Hermes CLI. The module tracks currently open chat surfaces across CLI, desktop/TUI, and gateway, enforces concurrent session limits, and generates human-readable limit messages naming current slot holders. The file was truncated, so the full implementation including the machine-readable section starting after line 99 was not captured.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/active_sessions.py
- Module manages cross-process active chat session leases, tracking open CLI/TUI/gateway surfaces including idle sessions without transcript rows
- Key components: ActiveSessionRegistryError, coerce_max_concurrent_sessions, resolve_max_concurrent_sessions, format_age, summarize_holders, active_session_limit_message
- Session limits are shared across CLI, desktop/TUI, and gateway surfaces; rejected surface is usually not the one holding slots
- Content was truncated after line 99, where a machine-readable section begins

## Concepts
- active session registry
- concurrent session limits
- cross-process session leasing

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/active_sessions.py`

_Importance: 5 · Confidence: 1_

---
type: Search
title: Repo-wide search for "state" paired with 8000 or "at most" phrasing
description: 6 matches across 6 Python files in ~/.hermes/hermes-agent; all matched "at most" throttling language, none matched the 8000 numeric pattern
resource: agentmemory://observation/obs_mv2iuedz_86fd986d536b
tags: ["state.db maintenance", "throttling / rate limiting", "at most once per interval", "VACUUM cadence", "polling interval", "log noise contract", "search"]
timestamp: 2026-10-10T15:00:46.288843+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 2
confidence: 1
---
# Summary

A content search across the hermes-agent Python codebase looked for lines combining "state" with a 8000 value or with "at most" throttling semantics. The 8000 alternative produced zero hits; the six hits all describe rate-limiting/throttling invariants around state.db maintenance, activity callbacks, TUI flush intervals, status bar polling, and log noise. This suggests the "at most once per interval" pattern is the codebase's standard idiom for bounding state-related work.

## Facts
- Search pattern: "state".*8000|8000.*"state"|state.*at most|at most.*state over *.py, content mode, limit 30, path /Users/davec/.hermes/hermes-agent
- total_count = 6 matches in 6 distinct files; no line matched the "8000" alternative
- hermes_state_maintenance.py:427 — state-owned rows cleanup with optional VACUUM, runs at most once per min_interval_hours; VACUUM has its own cadence
- tools/environments/base.py:173 — activity callback fired at most once every state['interval'] (default 10 s)
- tui_gateway/server.py:411 — mid-update loses at most one flush interval of session state
- gateway/run.py:3659 — opportunistic state.db maintenance (prune + optional VACUUM), at most once per min_interval_hours
- hermes_cli/cli_status_bar_mixin.py:407 — status bar title polls state.db at most every 1.5s (not on every repaint)
- tests/agent/lsp/test_eventlog.py:98 — steady-state contract: 1000 clean writes produce at most 1 INFO log

## Concepts
- state.db maintenance
- throttling / rate limiting
- at most once per interval
- VACUUM cadence
- polling interval
- log noise contract

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_maintenance.py`
- `/Users/davec/.hermes/hermes-agent/tools/environments/base.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_status_bar_mixin.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/lsp/test_eventlog.py`

_Importance: 2 · Confidence: 1_

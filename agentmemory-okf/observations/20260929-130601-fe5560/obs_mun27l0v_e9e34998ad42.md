---
type: Search
title: Located inflight turn helpers and MessageCompletePayload schema
description: Investigated tui_gateway session history and desktop submit call sites
resource: agentmemory://observation/obs_mun27l0v_e9e34998ad42
tags: ["inflight turn", "MessageCompletePayload", "prompt.submit", "search"]
timestamp: 2026-09-29T19:18:35.308775+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Inspected the tui_gateway codebase for inflight-turn helper definitions and the full `message.complete` payload schema. Also searched the desktop source tree for `prompt.submit` call sites, but no matches were captured.

## Facts
- `tui_gateway/session_history.py` defines `_start_inflight_turn`, `_append_inflight_delta`, and `_clear_inflight_turn` at lines 297, 313, and 340.
- `MessageCompletePayload` includes text, usage, status, reasoning, warning, response_previewed, response_transformed, billing, failure_reason, rendered, error, recoverable, error_surface, partial, and persisted_turn.
- The search for `"prompt.submit"` under `apps/desktop/src/` returned no matches in the captured output.

## Concepts
- inflight turn
- MessageCompletePayload
- prompt.submit

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_history.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/`

_Importance: 4 · Confidence: 1_

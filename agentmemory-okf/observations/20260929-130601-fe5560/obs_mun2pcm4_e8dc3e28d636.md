---
type: Search
title: Inspect display_kind usage in Hermes session history
description: Grep across the hermes-agent repo for display_kind and read bang_shell.py; output truncated before sed results.
resource: agentmemory://observation/obs_mun2pcm4_e8dc3e28d636
tags: ["display_kind", "session history persistence", "synthetic turn display", "steering messages", "skill invocation", "hidden scaffolding", "bang shell cwd resolution", "Hermes agent", "search"]
timestamp: 2026-09-29T19:32:24.217478+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

An exploratory grep mapped where display_kind is defined and consumed across the Hermes agent repo, clarifying the typed-row schema and special values hidden, skill_invocation, and steering. The command also attempted to read bang_shell.py for bang_shell_enabled and resolve_bang_cwd, but that output was cut off, so those details remain unverified.

## Facts
- session_history.py:179 defines _legacy_display_kind(role, text) to infer display_kind for rows persisted untyped.
- New rows are typed at turn start via persist_user_display_kind; display_kind is read with m.get("display_kind") or _legacy_display_kind(...).
- display_kind="hidden" marks model-facing scaffolding not caught by the "[System:" sniff; role not in _HISTORY_ROLES or display_kind=="hidden" skips inclusion.
- STEER_DISPLAY_KIND is used for user steering messages, and display_kind="skill_invocation" is set on skill invocation rows.
- Many files reference display_kind, including hermes_state_timeline.py, hermes_cli/session_schema_history.py, hermes_cli/web_routers/sessions.py, and session_lost_and_found.py plus several CLI mixins.
- Tests referencing display_kind include tests/agent/test_synthetic_turn_display_kind.py, test_steer_compaction_persistence.py, and test_resume_display.py.
- The sed dump of bang_shell.py (lines 23-110) for bang_shell_enabled and resolve_bang_cwd did not appear because the output was truncated.

## Concepts
- display_kind
- session history persistence
- synthetic turn display
- steering messages
- skill invocation
- hidden scaffolding
- bang shell cwd resolution
- Hermes agent

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_history.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_timeline.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/session_schema_history.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/sessions.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/session_lost_and_found.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_synthetic_turn_display_kind.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_resume_display.py`

_Importance: 3 · Confidence: 1_

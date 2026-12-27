---
type: CommandRun
title: Inspected tui_gateway tests layout and prompt.submit test coverage
description: Executed exploratory shell commands within /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muok3vlo_eb352abce5fa
tags: ["test discovery", "pytest", "tui_gateway tests", "prompt.submit tests", "commandrun"]
timestamp: 2026-09-30T20:27:21.656874+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

An exploratory Python script listed the tui_gateway test directory structure, searched the test tree for existing prompt.submit usages, and checked pytest availability. The results show a well-populated test suite with prompt.submit already exercised in CLI, agent, tools, and tui_gateway tests, but pytest could not be imported in the inspected environment.

## Facts
- Project root: /Users/davec/.hermes/hermes-agent
- tests/tui_gateway/ contains __init__.py, _compute_host_frames.py, conftest.py, contracts/, and numerous test_*.py files (e.g., test_approval_cancelled_on_reap.py, test_compute_host.py, test_compress_lock_skip.py)
- Files referencing 'prompt.submit': tests/conftest.py, tests/tools/test_async_delegation_orphan_sweep.py, tests/hermes_cli/test_seeded_interactive_query.py, tests/hermes_cli/test_cli_init.py, tests/hermes_cli/test_ctrl_enter_newline.py, tests/hermes_cli/test_audio_playback_guard.py, tests/agent/test_turn_context.py, tests/tui_gateway/test_subagent_snapshot.py, tests/tui_gateway/test_submit_row_session_target.py, tests/tui_gateway/test_lazy_session_regressions.py
- .venv and venv exist; python3 located at /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3
- pytest import failed with traceback; pytest availability could not be confirmed

## Concepts
- test discovery
- pytest
- tui_gateway tests
- prompt.submit tests

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/`
- `/Users/davec/.hermes/hermes-agent/tests/conftest.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_async_delegation_orphan_sweep.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_seeded_interactive_query.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_cli_init.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_ctrl_enter_newline.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_audio_playback_guard.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_turn_context.py`
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_subagent_snapshot.py`
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_submit_row_session_target.py`
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_lazy_session_regressions.py`

_Importance: 4 · Confidence: 1_

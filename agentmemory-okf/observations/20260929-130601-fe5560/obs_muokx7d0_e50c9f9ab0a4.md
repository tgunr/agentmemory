---
type: CommandRun
title: tui_gateway pytest run has broad failures
description: scripts/run_tests.sh for tui_gateway and bang shell mode
resource: agentmemory://observation/obs_muokx7d0_e50c9f9ab0a4
tags: ["pytest", "TUI gateway tests", "test regression", "collection error", "commandrun"]
timestamp: 2026-09-30T20:50:09.921887+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A full pytest run over the TUI gateway tests and bang shell mode test completed with widespread failures across many tui_gateway test modules. One module failed during collection, and the captured output did not include overall pass/fail totals or specific assertion messages.

## Facts
- Command ran scripts/run_tests.sh tests/tui_gateway/ tests/hermes_cli/test_bang_shell_mode.py.
- The run completed in 236.12 seconds.
- Multiple tui_gateway test files failed, with per-file failure counts from 1 to 31.
- tests/tui_gateway/test_tui_gateway_server.py had 31 failed tests.
- tests/tui_gateway/test_ephemeral_profile_override.py had a collection/import error and no tests ran.
- The captured pipeline exit code was 0 because output was piped through tail.
- No pass totals or individual assertion details were present in the captured tail output.

## Concepts
- pytest
- TUI gateway tests
- test regression
- collection error

## Files
- `tests/tui_gateway/test_gateway_owned_session_reap.py`
- `tests/tui_gateway/test_finalize_session_persist.py`
- `tests/tui_gateway/test_external_process_picker.py`
- `tests/tui_gateway/test_make_agent_prefill.py`
- `tests/tui_gateway/test_launch_db_home_override_race.py`
- `tests/tui_gateway/test_make_agent_personality_prompt.py`
- `tests/tui_gateway/test_pre_agent_fallback_notice.py`
- `tests/tui_gateway/test_profile_shell_hooks.py`
- `tests/tui_gateway/test_profiles_list_ui_meta_cache.py`
- `tests/tui_gateway/test_profiles_list_session_field_cache.py`
- `tests/tui_gateway/test_readiness_singleflight.py`
- `tests/tui_gateway/test_queued_prompt_restart_retire.py`
- `tests/tui_gateway/test_secret_capture_session.py`
- `tests/tui_gateway/test_profiles_list_canonical_session.py`
- `tests/tui_gateway/test_session_db_ownership_teardown.py`
- `tests/tui_gateway/test_stale_provider_resume_live.py`
- `tests/tui_gateway/test_subagent_snapshot.py`
- `tests/tui_gateway/test_tui_gateway_server.py`
- `tests/tui_gateway/test_ephemeral_profile_override.py`

_Importance: 5 · Confidence: 1_

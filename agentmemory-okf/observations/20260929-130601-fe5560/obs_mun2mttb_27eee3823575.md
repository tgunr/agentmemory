---
type: CommandRun
title: Inspected bang shell handling and session workdir API in Hermes CLI/TUI
description: Ran grep checks over cli_tui_runtime_mixin.py and tui_gateway/session_workdir.py to map input handling and workdir helpers
resource: agentmemory://observation/obs_mun2mttb_27eee3823575
tags: ["bang shell command handling", "slash command dispatch", "TUI runtime mixin", "session workdir API", "terminal backend selection", "paste reference expansion", "commandrun"]
timestamp: 2026-09-29T19:30:26.541533+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

An exploratory code inspection mapped how the CLI/TUI runtime handles bang shell commands versus slash commands and how session workdir helpers are structured. This clarifies the dispatch order for user input and the set of workdir/backend utilities available in the gateway module.

## Facts
- In cli_tui_runtime_mixin.py (around lines 98-120), input handling first consumes pending resume selections via _consume_pending_resume_selection when _pending_resume_sessions is set and user_input is a bare number after /resume.
- The same block checks self.handle_bang_shell(user_input) before slash-command detection; if it returns True the turn returns early. Otherwise it checks _looks_like_slash_command and calls self._tui_run_slash_input(user_input), returning if that yields None.
- After command handling, _PASTE_REF_RE matches trigger _expand_paste_references(user_input); then a blank line and _print_user_message_preview are emitted, and submit_images count is displayed.
- The block sets self._agent_running and self._interactive_turn to True, resets self._pet_turn_error and self._pet_reasoning to False, and calls self._turn_summary_begin() before the agent turn.
- session_workdir.py defines helpers including _normalize_completion_path, _completion_cwd, _workdir_terminal_cfg, _profile_terminal_policy, _policy_backend, _bound_terminal_backend, _cwd_is_remote, _declared_remote_profile_cwd, _is_remote_cwd_shape, _profile_workspace_cwd, _workspace_cwd, _terminal_task_cwd, _terminal_task_cwd_with_source, _session_cwd, _context_cwd_is_launch_artifact, _persisted_session_cwd, _heal_dead_cwd, _session_is_local_backend, _effective_terminal_backend, _display_session_cwd, _reconcile_session_cwd_from_terminal, _register_session_cwd, _workdir_owner_db, _persist_session_git_meta, _persist_session_cwd_and_schedule_git_meta, _set_session_cwd, and register(server).
- The execute_code run completed with status success and exit_code 0; output was truncated after the tool_calls_made and kernel metadata fields.

## Concepts
- bang shell command handling
- slash command dispatch
- TUI runtime mixin
- session workdir API
- terminal backend selection
- paste reference expansion

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_runtime_mixin.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 3 · Confidence: 1_

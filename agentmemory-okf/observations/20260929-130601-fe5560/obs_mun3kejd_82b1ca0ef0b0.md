---
type: CommandRun
title: Symbol lookup for guard and workdir functions returned no matches
description: execute_code ran grep across Hermes agent tools, hermes_cli, and tui_gateway
resource: agentmemory://observation/obs_mun3kejd_82b1ca0ef0b0
tags: ["grep symbol search", "fail-open guards", "session workdir API", "commandrun"]
timestamp: 2026-09-29T19:56:33.048175+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The agent executed a Python snippet invoking grep to locate `_check_all_guards`, `_check_all_guards_impl`, and `_persist_assistant_row` definitions and to enumerate session_workdir.py's API. None of the three target functions were found, indicating they may be missing, renamed, or defined elsewhere; session_workdir.py confirms a large session workdir/CWD management module ending with `register(server)` at line 665.

## Facts
- grep for `def _check_all_guards` in terminal_guard.py and guards.py returned no matches
- grep for `def _check_all_guards_impl` across tools/ and hermes_cli/ returned no matches
- grep for `def _persist_assistant_row` in tui_gateway/ returned no matches
- session_workdir.py exposes functions from line 14 (_normalize_completion_path) through line 665 (register(server))
- session_workdir.py functions include _workdir_terminal_cfg, _profile_terminal_policy, _terminal_task_cwd, _session_cwd, _ensure_session_db_row, _set_session_cwd, _persist_session_git_meta, among others
- Shell SyntaxWarning: "\|" is an invalid escape sequence in the grep regex pattern

## Concepts
- grep symbol search
- fail-open guards
- session workdir API

## Files
- `/Users/davec/.hermes/hermes-agent/tools/terminal_guard.py`
- `/Users/davec/.hermes/hermes-agent/tools/guards.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 5 · Confidence: 1_

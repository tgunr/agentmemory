---
type: CommandRun
title: Inspected /resume handler in cli_commands_mixin.py
description: Read lines 1270-1319 via execute_code to trace caller context near line 1383
resource: agentmemory://observation/obs_munxgtqo_190214fea8f1
tags: ["CLI resume command", "session switching", "session database", "CLI command handler mixin", "pending session selection", "commandrun"]
timestamp: 2026-09-30T09:53:34.605735+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

The read reveals the /resume command handler in cli_commands_mixin.py, including how a pending bare-number session list is armed and how switching updates session state and histories. This clarifies the resume flow and the caller context intended around line 1383, though the displayed range stopped at line 1319.

## Facts
- execute_code ran Python using hermes_tools.read_file on /Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py with offset 1270 and limit 50.
- The file has 2754 total lines and 149826 bytes; the read returned lines 1270-1319 and was truncated, with offset 1320 suggested for more.
- The inspected range contains the _handle_resume_command method beginning near line 1276.
- The handler returns an agent-busy message when self._agent_running is True.
- It imports _sync_process_session_id from cli, parses the target with _command_arg, strips surrounding placeholder brackets or quotes, and prints usage if no target remains.
- With no target it calls _show_recent_sessions with reason "resume"; if sessions are shown it sets self._pending_resume_sessions to self._list_recent_sessions with limit 10 to support a bare-number follow-up.
- An explicit target clears pending state, requires self._session_db, resolves via self._resolve_resume_target, and returns without switching if unresolved or already current.
- A switch calls _end_current_session with "resumed_other", updates self.session_id, self._resumed, and self._pending_title, then syncs process and agent session IDs with parent_session_id set to the old session and reason "resume".
- It loads get_resume_conversations for the target into model_history and display_history, strips session metadata with _without_session_meta, reopens the target in a suppressed exception block, and builds the title from session_meta title when present.

## Concepts
- CLI resume command
- session switching
- session database
- CLI command handler mixin
- pending session selection

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`

_Importance: 3 · Confidence: 1_

---
type: FileRead
title: Read /branch session-fork implementation in CLI command mixin
description: Inspection of the /branch handler in Hermes CLI command mixin
resource: agentmemory://observation/obs_munxehqg_9db1d3e9a2fe
tags: ["CLI slash commands", "session branching", "session database lineage", "system prompt caching", "API content sidecar", "message copying", "fileread"]
timestamp: 2026-09-30T09:51:45.733178+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

The tool inspected the /branch slash-command handler in the Hermes CLI command mixin, revealing how session forking preserves history and cache warmth. The implementation prioritizes creating the child session before ending the parent and uses best-effort message copying with API content sidecars. This matters for session lineage, rollback safety, and efficient branch continuation.

## Facts
- Read via execute_code/read_file from /Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py with offset 1383 and limit 90; status success but output truncated after about line 1430.
- The function _handle_branch_command(cmd_original) implements /branch [name] and forks the current session into an independent copy of the full history.
- It refuses to run when _agent_running is true, requiring the current turn to finish first; it also returns errors when conversation_history is empty or _session_db is unavailable.
- Branch arguments are parsed by gateway.slash_commands_branch_thread.parse_branch_args; a new id is minted with mint_session_id(now), and the title comes from the provided name or get_next_title_in_lineage using the current title or branch fallback.
- The child session is created before the parent is ended, using _session_db.create_session with source from HERMES_SESSION_SOURCE or cli, model, parent_session_id, system_prompt from agent._cached_system_prompt or the stored session prompt, and model_config containing max_iterations, reasoning_config, and _branched_from.
- Creating the child first prevents a failed create_session from leaving the parent ended with end_reason branched and no branch, addressing issue #11030.
- After successful creation, _end_current_session is called with branched; the stable _branched_from marker keeps the branch visible in /resume and /sessions even if the parent is later re-ended with a different end_reason.
- Message copying is best-effort through _session_db.append_messages_batch, using extract_api_content_sidecar and _BRANCH_COPY_KEYS; a failed copy still yields a usable branch, and the api_content sidecar lets the branch replay the parent exact wire bytes for warm cache.
- The child is given the parent exact system prompt so the first turn does not rebuild or re-probe the workspace and lose the warm cache at byte 0.

## Concepts
- CLI slash commands
- session branching
- session database lineage
- system prompt caching
- API content sidecar
- message copying

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`

_Importance: 4 · Confidence: 1_

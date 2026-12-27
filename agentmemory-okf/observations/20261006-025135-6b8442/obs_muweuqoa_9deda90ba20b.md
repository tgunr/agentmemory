---
type: CommandRun
title: Inspected /branch session-fork handler implementation
description: hermes-cli session fork and warm-cache transcript copy
resource: agentmemory://observation/obs_muweuqoa_9deda90ba20b
tags: ["session branching", "CLI slash commands", "conversation history copying", "session database", "commandrun"]
timestamp: 2026-10-06T08:22:26.693136+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

Inspected the /branch slash-command implementation to understand how sessions are forked. The handler creates the child session before ending the parent, copies the system prompt and transcript (including api_content sidecar) so the branch resumes with warm cache, and refuses to operate mid-turn.

## Facts
- _handle_branch_command in hermes_cli/cli_commands_mixin.py (around lines 1370-1440) forks the current session into an independent copy of full history
- Refuses mid-turn when _agent_running is True, mirroring /handoff behavior
- Creates child session via create_session before ending parent with end_reason="branched" (safeguard for issue #11030)
- Copies parent's system prompt and transcript including api_content sidecar, _BRANCH_COPY_KEYS, and message_identity so the branch replays parent wire bytes with warm cache
- CLI has no threads; parse_branch_args from gateway.slash_commands_branch_thread strips --here so it never becomes a title
- grep for def _load_cfg in tui_gateway/methods_tools.py was requested but output was truncated

## Concepts
- session branching
- CLI slash commands
- conversation history copying
- session database

## Files
- `hermes_cli/cli_commands_mixin.py`
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_

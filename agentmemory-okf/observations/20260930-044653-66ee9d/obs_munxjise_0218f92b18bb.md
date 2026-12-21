---
type: FileRead
title: Hermes CLI /branch command handler implementation
description: Reading _handle_branch_command in cli_commands_mixin.py at line 1383
resource: agentmemory://observation/obs_munxjise_0218f92b18bb
tags: ["Session branching", "CLI command handler", "Hermes agent fork", "_branched_from marker", "Warm cache / api_content sidecar", "fileread"]
timestamp: 2026-09-30T09:55:40.380872+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

The observation reveals the _handle_branch_command implementation in the Hermes CLI, which forks the current session into a new independent copy preserving full history. It safely creates the child session before ending the parent to avoid leaving the user on an ended session if creation fails (#11030), and copies the parent's system prompt and message transcript including an api_content sidecar so the branch starts with a warm cache.

## Facts
- Method _handle_branch_command at line 1383 of cli_commands_mixin.py handles /branch [name] to fork the current session into an independent copy of full history
- Refuses mid-turn if self._agent_running is True, mirroring /handoff behavior
- Requires non-empty conversation_history and an available _session_db
- Parses branch name via parse_branch_args from gateway.slash_commands_branch_thread
- Creates child session BEFORE ending parent (bug fix #11030) so a failed create_session leaves the user's session open
- Preserves _branched_from marker in model_config to keep branch visible in /resume and /sessions
- Copies parent's cached system prompt to the child so the first branch turn does not lose the warm cache
- Copies messages to new session with api_content sidecar for exact wire-bytes replay and _BRANCH_COPY_KEYS fields
- Ends the parent session with end_reason="branched" after child creation succeeds

## Concepts
- Session branching
- CLI command handler
- Hermes agent fork
- _branched_from marker
- Warm cache / api_content sidecar

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`

_Importance: 5 · Confidence: 1_

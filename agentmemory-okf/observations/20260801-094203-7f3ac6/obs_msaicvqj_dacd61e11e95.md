---
type: CommandRun
title: Inspected /shell CLI command commit in hermes-agent
description: git show e43368689 for hermes_cli/commands.py
resource: agentmemory://observation/obs_msaicvqj_dacd61e11e95
tags: ["git show commit diff inspection", "COMMAND_REGISTRY", "CLI-only command gating (cli_only flag)", "Python command definition pattern", "commandrun"]
timestamp: 2026-08-01T15:10:11.354135+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 3
confidence: 1
---
# Summary

A terminal command inspected a historical commit in the local hermes-agent repo to confirm how the CLI-only /shell command was registered. The relevant detail is that the command is defined in hermes_cli/commands.py via the COMMAND_REGISTRY list, with cli_only=True restricting it to CLI use. This matters for understanding command registration patterns and CLI-only gating in the codebase.

## Facts
- Commit e43368689d43568632065e2587287b59c5b8063d authored by Dave Carlton <davec@mac.com>, dated Mon Jun 15 08:54:58 2026 -0500, message "feat(cli): add /shell command for direct shell execution (CLI-only)"
- Diff modifies hermes_cli/commands.py, inserting a new entry into COMMAND_REGISTRY: CommandDef("shell", "Execute a shell command directly (CLI only)", "Tools & Skills", cli_only=True, args_hint="<command>")
- Entry placed between the existing "plugins" command and the "commands" browse command in the registry; uses index position after line ~292
- The command is marked cli_only=True, meaning it is available in the CLI only and not exposed to the agent/tools layer

## Concepts
- git show commit diff inspection
- COMMAND_REGISTRY
- CLI-only command gating (cli_only flag)
- Python command definition pattern

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 3 · Confidence: 1_

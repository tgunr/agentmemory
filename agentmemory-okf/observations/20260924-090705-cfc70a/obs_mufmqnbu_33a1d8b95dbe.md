---
type: FileRead
title: Read bang shell gateway implementation
description: Gateway-side bang shell implementation for non-CLI Hermes surfaces
resource: agentmemory://observation/obs_mufmqnbu_33a1d8b95dbe
tags: ["bang shell", "gateway platforms", "Hermes agent", "terminal approval guards", "secret-filtered environment", "subprocess execution", "JSON-RPC sidecar", "fileread"]
timestamp: 2026-09-24T14:31:07.669169+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

The file read exposed the gateway-side implementation of bang shell commands, including parsing, secret-filtered environments, approval gating, and subprocess execution. It routes user-prefixed bang commands to shell execution and plain text output for gateway and TUI surfaces while avoiding model turns. The observed content stopped mid subprocess.Popen, limiting visibility of the final subprocess handling.

## Facts
- The file implements bang shell mode for non-CLI Hermes surfaces: shell commands execute and return merged output as plain text without consuming a model turn.
- The interactive CLI already has hermes_cli.bang_shell and streams directly to the terminal; this module serves gateway platforms such as WebUI chat, Telegram, Discord, and the sidecar JSON-RPC path used by the desktop/dashboard TUI.
- DEFAULT_TIMEOUT is 120. is_bang_command returns True only when text is a string and text.strip().startswith("!"), so only a leading bang after surrounding whitespace counts and prompts like "fix the bug!" remain ordinary.
- parse_bang_command returns the stripped text after a leading bang, or an empty string when not a bang command or bare; "!!" yields "!" because the second bang is treated as shell history expansion rather than Hermes syntax.
- _gateway_env tries tools.environments.local.build_subprocess_env; if unavailable it builds a stripped os.environ and removes OPENAI_API_KEY, ANTHROPIC_API_KEY, OPENROUTER_API_KEY, ABACUS_API_KEY, KILO_API_KEY, OPENAI_COMPATIBLE_API_KEY, API_KEY, SECRET, and TOKEN.
- check_bang_approval calls tools.terminal_tool._check_all_guards(command, "local", has_host_access=False), returning an approval dict with approved and message fields; on exception it falls back to approved True with message None, treating a broken install as not a policy decision.
- run_bang_command(command, cwd=None, timeout=DEFAULT_TIMEOUT) returns a tuple of exit_code and merged_output; the caller must surface output, and nothing is appended to the agent or history transcript beyond the returned text.
- run_bang_command expands cwd and disables it if it is not a directory, tries hermes_cli._subprocess_compat.windows_hide_flags for Windows creation flags and falls back to 0, then begins a subprocess.Popen call.
- The read output was truncated inside the subprocess.Popen call, so the remaining execution and return logic was not observed.

## Concepts
- bang shell
- gateway platforms
- Hermes agent
- terminal approval guards
- secret-filtered environment
- subprocess execution
- JSON-RPC sidecar

## Files
- `~/.hermes/hermes-agent/gateway/bang_shell.py`

_Importance: 3 · Confidence: 1_

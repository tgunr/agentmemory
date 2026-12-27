---
type: Observation
title: Inspected Hermes CLI bang-shell handler
description: Code inspection of handle_bang_shell and bang_shell.py via execute_code
resource: agentmemory://observation/obs_mun2om3p_d15d5f85ca50
tags: ["Hermes CLI", "bang shell", "CLI input routing", "command approval", "subprocess execution", "gateway and cron execution guard", "ANSI rich text output", "observation"]
timestamp: 2026-09-29T19:31:49.854984+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

The inspection mapped the Hermes CLI's bang-shell execution path: commands beginning with ! are handled locally before normal agent routing and require an approval check. The implementation delegates parsing, enabling, approval, working-directory resolution, and subprocess execution to hermes_cli.bang_shell, while the CLI mixin only formats output and returns whether the input was consumed.

## Facts
- handle_bang_shell is defined at cli_info_mixin.py line 469 and accepts text: str, returning bool.
- It is dispatched before slash routing and before queuing anything for the agent, so a bang command never becomes a turn and does not touch conversation_history or prompt/role alternation.
- It imports USAGE_HINT, bang_shell_enabled, check_bang_approval, is_bang_command, parse_bang_command, resolve_bang_cwd, and run_bang_command from hermes_cli.bang_shell, plus _rich_text_from_ansi from cli.
- It returns False when text is not a bang command or when bang_shell_enabled() is false, covering gateway, cron, and API contexts so those routes normally.
- A bare ! prints USAGE_HINT and returns True; parse_bang_command returning no command triggers the usage hint.
- Approval is checked with check_bang_approval; if approved is false it prints a bold red denial or approval message and returns True without executing.
- Execution calls run_bang_command with cwd from resolve_bang_cwd(getattr(self, session_id, None)) and a writer that prints ANSI-rich output through self._console_print.
- A nonzero exit prints a dim ! exited code message; the handler returns True after execution or denial.
- The command also grepped bang_shell.py for top-level def/class symbols, but the returned output was truncated before that function list was visible.

## Concepts
- Hermes CLI
- bang shell
- CLI input routing
- command approval
- subprocess execution
- gateway and cron execution guard
- ANSI rich text output

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 3 · Confidence: 1_

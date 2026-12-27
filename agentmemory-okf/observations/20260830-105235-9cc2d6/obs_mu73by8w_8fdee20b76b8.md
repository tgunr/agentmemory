---
type: CommandRun
title: Pytest failures in quick command argument substitution tests
description: 8 failed, 15 passed across quick command args and subprocess encoding test modules
resource: agentmemory://observation/obs_mu73by8w_8fdee20b76b8
tags: ["quick command placeholder substitution ($1/$@)", "subprocess encoding", "pytest", "shell command execution", "commandrun"]
timestamp: 2026-09-18T15:05:39.869751+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 6
confidence: 1
---
# Summary

Pytest run identified 8 failures total. Seven AssertionErrors in test_quick_command_args.py indicate broken $1/$@ placeholder substitution behavior for quick commands. One NameError in test_subprocess_encoding.py suggests a missing import or undefined name (truncated as 'su...') in the subprocess encoding test path. The cli.py _run_quick_command method shows exec commands run via subprocess.run with shell=True and UTF-8 replace error handling.

## Facts
- Working directory: ~/.hermes/hermes-agent
- Tests run: tests/hermes_cli/test_quick_command_args.py, tests/hermes_cli/test_quick_commands.py, tests/tui_gateway/test_subprocess_encoding.py
- 7 failures in tests/hermes_cli/test_quick_command_args.py: test_double_quoted_placeholder_yields_single_arg, test_single_quoted_placeholder_yields_single_arg, test_bare_placeholder_yields_single_arg, test_prompt_with_metacharacters_survives, test_dollar_at_splits_words, test_empty_arg_substitutes_quoted_empty, test_cli_call_site_patched
- 1 failure in tests/tui_gateway/test_subprocess_encoding.py: test_quick_command_exec_uses_utf8_replace (NameError: name 'su...', likely substitute_quick_command_arg missing)
- cli.py _run_quick_command calls subprocess.run(shell=True, encoding="utf-8", errors="replace") for exec type quick commands
- hermes_cli/quick_command_args.py documents three dispatch paths needing $1/$@ substitution before subprocess.run: cli.py, gateway/run_inbound.py, tui_gateway/methods_tools.py

## Concepts
- quick command placeholder substitution ($1/$@)
- subprocess encoding
- pytest
- shell command execution

## Files
- `tests/hermes_cli/test_quick_command_args.py`
- `tests/hermes_cli/test_quick_commands.py`
- `tests/tui_gateway/test_subprocess_encoding.py`
- `cli.py`
- `hermes_cli/quick_command_args.py`

_Importance: 6 · Confidence: 1_

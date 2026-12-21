---
type: CommandRun
title: Locate slash.exec and command.dispatch handling in Hermes CLI
description: Terminal grep in ~/.hermes/hermes-agent for slash command execution and dispatch handlers
resource: agentmemory://observation/obs_mt2zbyxj_3e9cf9c38627
tags: ["slash.exec RPC", "Hermes CLI slash command execution", "command dispatch", "gateway method routing", "worker spawning and active-session lease", "commandrun"]
timestamp: 2026-08-21T13:22:55.250159+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

A terminal grep was run to trace how slash.exec commands and command.dispatch are handled in the Hermes agent CLI. It found slash execution implemented through hermes_cli.slash_exec and wired into cli_commands_mixin, with extensive tests in test_tui_gateway_server.py; command.dispatch results were cut off by output truncation.

## Facts
- Searched Python files under ~/.hermes/hermes-agent, excluding node_modules, __pycache__, and .pyc, for slash.exec, 'slash', command.dispatch, and 'command'.
- cli_commands_mixin.py imports CommandContext and execute_command from hermes_cli.slash_exec at lines 803 and 2343.
- commands.py lines 122-124 document that a name is a key in hermes_cli.slash_exec.EXECUTORS for a pure formatter and should resolve through hermes_cli.slash_exec.run_execute.
- tests/test_tui_gateway_server.py contains many slash.exec RPC tests, including method strings at lines 499, 9381, 9936, and 16685, plus tests for the here [N] mirror, build-thread worker spawning, and concurrent first-use single-worker behavior around lines 12669-12919 and 16630-16698.
- Test comments indicate slash.exec spawns workers on demand and eager pre-warm was removed; concurrent first use must spawn a single worker.
- tests/conftest.py line 802 warns about _methods["slash.exec"] and active-session lease handling.
- tests/hermes_cli/test_commands_execute.py begins invariant tests for registry-owned slash execution tied to CommandDef execution fields.
- The visible command.dispatch and 'command' grep results were not present before the output was truncated.

## Concepts
- slash.exec RPC
- Hermes CLI slash command execution
- command dispatch
- gateway method routing
- worker spawning and active-session lease

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_tui_gateway_server.py`
- `/Users/davec/.hermes/hermes-agent/tests/conftest.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_commands_execute.py`

_Importance: 5 · Confidence: 1_

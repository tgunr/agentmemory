---
type: Search
title: Found quick command and subprocess shell usage in Hermes agent
description: Searched cli.py and gateway/run_inbound.py for command execution patterns
resource: agentmemory://observation/obs_mu6wi5v8_a3054ff38bb5
tags: ["quick commands", "asyncio.create_subprocess_shell", "command execution", "search"]
timestamp: 2026-09-18T11:54:32.366654+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

Searched the Hermes agent codebase for quick command implementation and subprocess shell usage. Found _run_quick_command defined and called in cli.py, _hm_quick_commands config lookup and asyncio.create_subprocess_shell in gateway/run_inbound.py. One subprocess encoding test exists but no dedicated quick commands test file was found.

## Facts
- cli.py line 3274 calls self._run_quick_command(base_cmd, quick_commands[bare], user_args)
- cli.py line 3285 defines def _run_quick_command(self, base_cmd: str, qcmd: dict, user_args: str) -> bool
- gateway/run_inbound.py line 721-724 defines _hm_quick_commands() returning user-defined quick_commands mapping from config
- gateway/run_inbound.py line 804 looks up qcmd via self._hm_quick_commands().get(command)
- gateway/run_inbound.py line 1000 uses await asyncio.create_subprocess_shell()
- gateway/run_inbound.py line 1024 retrieves qcmd = self._hm_quick_commands().get(command)
- Test file tests/tui_gateway/test_subprocess_encoding.py exists at /Users/davec/.hermes/hermes-agent/
- Test file tests/cli/test_quick_commands.py does NOT exist at /Users/davec/.hermes/hermes-agent/

## Concepts
- quick commands
- asyncio.create_subprocess_shell
- command execution

## Files
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/gateway/run_inbound.py`
- `~/.hermes/hermes-agent/tests/tui_gateway/test_subprocess_encoding.py`
- `~/.hermes/hermes-agent/tests/cli/test_quick_commands.py`

_Importance: 5 · Confidence: 1_

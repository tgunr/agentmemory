---
type: FileRead
title: Hermes slash-command dispatch paths reference
description: Skill reference describing three buggy quick_commands dispatch paths and their fixes
resource: agentmemory://observation/obs_mu6z2dvm_0fcd20cf4b34
tags: ["quick_commands", "slash command dispatch", "shlex.quote", "subprocess shell substitution", "gateway HTTP/WS dispatch", "CLI direct dispatch", "desktop WebSocket dispatch", "fileread"]
timestamp: 2026-09-18T13:06:15.104801+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 6
confidence: 1
---
# Summary

The reference documents three dispatch paths for Hermes quick_commands and identifies the same argument-substitution bug in each. It specifies exact files, entry points, shell calls, argument sources, and where to insert the shlex.quote-based fix, plus a cross-path verification checklist.

## Facts
- File read: references/dispatch-paths.md from skill hermes-slash-command-dispatch
- Path 1 is gateway/run.py near line 17928: _handle_message quick_commands branch calls asyncio.create_subprocess_shell(exec_cmd, ...) with args from event.get_command_args().strip()
- Path 2 is cli.py around lines 12328-12357: process_command calls subprocess.run(exec_cmd, shell=True, ...) with args from cmd_original; fix belongs inside the type == "exec" block
- Path 3 is tui_gateway/methods_tools.py: _dispatch_quick calls subprocess.run(cmd, shell=True, ...) using params["arg"]; _substitute_quick_command_args exists but was not called
- All three paths pass the configured command verbatim, so $1/$@ expand to empty
- Required fix is shlex.quote(user_args) substitution before each shell call; Path 3 uses cmd = _substitute_quick_command_args(cmd, arg) guarded by if arg:
- Config source is ~/.hermes/config.yaml under quick_commands.<name>.command

## Concepts
- quick_commands
- slash command dispatch
- shlex.quote
- subprocess shell substitution
- gateway HTTP/WS dispatch
- CLI direct dispatch
- desktop WebSocket dispatch

## Files
- `references/dispatch-paths.md`
- `~/.hermes/hermes-agent/gateway/run.py`
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_

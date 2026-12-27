---
type: FileRead
title: Hermes slash-command dispatch paths and argument-substitution bugs
description: Viewed references/dispatch-paths.md via skill_view
resource: agentmemory://observation/obs_mu72cxr9_d2b22f527ccb
tags: ["slash command dispatch", "quick command argument substitution", "$1/$@ shell expansion", "hermes_cli/quick_command_args.py", "fileread"]
timestamp: 2026-09-18T14:38:26.263673+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 7
confidence: 1
---
# Summary

Observed a reference document detailing three Hermes slash-command dispatch paths, each with the same bug: user args ($1/$@) are not substituted before the shell command runs, causing empty argv and failures like "No prompt argument". The shared helper substitute_quick_command_args exists but call sites were dropped during refactors. The document specifies exact fix locations and a verification checklist spanning grep, pytest, and gateway restart.

## Facts
- Three dispatch paths exist for Hermes slash commands: gateway HTTP/WS (run_inbound.py), CLI direct (cli.py), and desktop WebSocket (tui_gateway/methods_tools.py)
- All three paths must call substitute_quick_command_args from hermes_cli/quick_command_args.py to replace $1/$@ with user args before shell execution
- Path 1 bug: exec_cmd passed verbatim to asyncio.create_subprocess_shell; $1/$@ expand to empty
- Path 2 bug: exec_cmd passed verbatim to subprocess.run(shell=True); $1/$@ expand to nothing
- Path 3 bug: config command passed verbatim to subprocess.run in _dispatch_quick; helper present but never called; child script received empty argv and exited "No prompt argument"
- Cross-path checklist: grep for substitute_quick_command_args in all three files, run pytest tests/hermes_cli/test_quick_command_args.py, restart gateway after patching
- Gateway heartbeat file at ~/.hermes/state/gateway.heartbeat records its PID; launched by launchd plist ai.hermes.gateway or hermes gateway run

## Concepts
- slash command dispatch
- quick command argument substitution
- $1/$@ shell expansion
- hermes_cli/quick_command_args.py

## Files
- `references/dispatch-paths.md`
- `~/.hermes/hermes-agent/gateway/run_inbound.py`
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `~/.hermes/hermes-agent/hermes_cli/quick_command_args.py`

_Importance: 7 · Confidence: 1_

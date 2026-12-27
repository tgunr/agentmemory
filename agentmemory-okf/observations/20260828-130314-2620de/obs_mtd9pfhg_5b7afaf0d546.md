---
type: discovery
title: Hermes quick_commands $1/$@ substitution bug across three dispatch paths
description: Read SKILL.md documenting the bug and fix for slash command argument injection
resource: agentmemory://observation/obs_mtd9pfhg_5b7afaf0d546
tags: ["quick_commands argument substitution", "shlex.quote shell escaping", "Hermes slash command dispatch", "クイックコマンド引数置換", "discovery"]
timestamp: 2026-08-28T18:11:01.153520+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 7
confidence: 1
---
# Summary

The observation documents a bug in Hermes where slash command arguments ($1/$@) are not substituted into quick_commands exec commands across three dispatch paths (gateway HTTP/WS, CLI direct, desktop WebSocket). The naive fix breaks when config wraps $1 in double quotes because shlex.quote produces single quotes that become literal characters inside shell double quotes. The correct approach replaces quoted forms before bare placeholders.

## Facts
- Three code paths execute quick_commands type: exec commands: gateway/run.py, cli.py, tui_gateway/methods_tools.py; all three must be patched
- Bug: exec_cmd string is passed verbatim to shell subprocess; $1/$@ expand to nothing because user args from event.get_command_args() are never injected
- Fix: substitute $1/$@ with shlex.quote(user_args) before calling create_subprocess_shell or subprocess.run(shell=True)
- Quote-nesting pitfall: config often wraps $1 in double quotes ("$1"); naive replace("$1", shlex.quote(args)) leaves double quotes around single-quoted result, making quotes literal inside double quotes
- Correct fix order: replace entire quoted forms first ("$1", "$@", '$1', '$@'), then fall back to bare $1/$@ substitution
- quoted_one = shlex.quote(user_args) (one arg); quoted_all = " ".join(shlex.quote(w) for w in shlex.split(user_args)) (each word its own arg)

## Concepts
- quick_commands argument substitution
- shlex.quote shell escaping
- Hermes slash command dispatch
- クイックコマンド引数置換

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `~/.hermes/hermes-agent/gateway/run.py`
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 7 · Confidence: 1_

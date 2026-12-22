---
type: discovery
title: Hermes slash command dispatch skill viewed
description: skill_view for hermes-slash-command-dispatch
resource: agentmemory://observation/obs_mtf8egax_9b8ba6fc0eb2
tags: ["Hermes slash command dispatch", "quick_commands exec alias", "shell argument injection shlex.quote", "discovery"]
timestamp: 2026-08-30T03:10:01.732802+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 6
confidence: 1
---
# Summary

Viewed the hermes-slash-command-dispatch skill, which documents why Hermes slash commands like /optimize, /classify, and /route run but receive empty arguments or unsupported type errors. The skill identifies two root causes: invalid type: slash config (only exec/alias are supported) and quick_commands missing from the active profile. It describes three dispatch paths (cli.py, gateway/run.py, tui_gateway/methods_tools.py) that all need patching to inject user args via shlex.quote instead of passing exec_cmd verbatim.

## Facts
- Skill name: hermes-slash-command-dispatch; description: Fix Hermes slash commands that run but receive empty args.
- Tags: hermes, slash-command, dispatch, quick_commands, exec, shlex, shell-quoting
- Valid quick_command types are only exec and alias; type: slash is invalid and causes unsupported type errors in cli.py, gateway/run.py, and tui_gateway/methods_tools.py.
- Each profile has its own config at ~/.hermes/profiles/<name>/config.yaml; quick_commands defined in one profile do not exist in another.
- Three dispatch paths must all be patched: cli.py, gateway/run.py (~/.hermes/hermes-agent/gateway/run.py), and tui_gateway/methods_tools.py.
- Bug: exec_cmd is passed verbatim to asyncio.create_subprocess_shell; $1/$@ expand to nothing and user args from event.get_command_args() are never injected.
- Fix involves substituting $1/$@ with user args using shlex.quote for safe shell quoting.

## Concepts
- Hermes slash command dispatch
- quick_commands exec alias
- shell argument injection shlex.quote

## Files
- `~/.hermes/hermes-agent/gateway/run.py`
- `cli.py`
- `tui_gateway/methods_tools.py`
- `~/.hermes/profiles/<name>/config.yaml`

_Importance: 6 · Confidence: 1_

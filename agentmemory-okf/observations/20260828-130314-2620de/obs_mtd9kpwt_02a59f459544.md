---
type: Search
title: Hermes quick_commands dispatch debugging findings
description: Search of /Users/davec/.hermes for quick_commands, profile configs, and slash command dispatch patterns (222 matches)
resource: agentmemory://observation/obs_mtd9kpwt_02a59f459544
tags: ["Hermes quick_commands", "slash command dispatch", "profile config.yaml isolation", "shell positional parameters $1 $@", "asyncio.create_subprocess_shell and subprocess.run shell=True", "CLI/gateway/TUI code paths", "search"]
timestamp: 2026-08-28T18:07:21.387567+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 6
confidence: 1
---
# Summary

A broad search across the Hermes config/skills directory surfaced a debugging skill explaining why custom slash commands fail. The main insight is that quick_commands only support exec/alias types, not slash, and that all three dispatch paths must be patched for argument substitution to work.

## Facts
- Search returned 222 matches across /Users/davec/.hermes; output was truncated after the first file, so more matches exist.
- Key file: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md documents Hermes slash command dispatch.
- Root cause #1: quick_commands.<name>.type accepts ONLY 'exec' and 'alias'; 'type: slash' is invalid and produces "Quick command 'X' has unsupported type (supported: 'exec', 'alias')".
- Fix for invalid type: set type: exec for shell commands or type: alias to redirect to another slash command; args_hint and description are optional metadata.
- Root cause #2: each profile has its own config.yaml at ~/.hermes/profiles/<name>/config.yaml, so a quick_command defined in one profile does not exist in another.
- There are three dispatch paths that must all be patched to substitute $1/$@ with user args: gateway/run.py, cli.py, and tui_gateway/methods_tools.py.
- gateway/run.py handles gateway HTTP/WS dispatch (desktop app, TUI) via asyncio.create_subprocess_shell; the exec_cmd is passed verbatim and $1/$@ expand to nothing because user prompt from event.get_command_args() is never injected.
- cli.py handles `hermes <command> <args>` via subprocess.run(exec_cmd, shell=True, ...); config.yaml typically wraps $1 in quotes.
- Search terms used included def find_project, /pu, pu:, quick_commands, and profile use.

## Concepts
- Hermes quick_commands
- slash command dispatch
- profile config.yaml isolation
- shell positional parameters $1 $@
- asyncio.create_subprocess_shell and subprocess.run shell=True
- CLI/gateway/TUI code paths

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 6 · Confidence: 1_

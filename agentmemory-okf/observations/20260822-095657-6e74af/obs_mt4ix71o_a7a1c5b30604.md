---
type: FileRead
title: Read hermes-slash-command-dispatch SKILL.md (lines 1-40)
description: Skill documenting fix for Hermes slash commands receiving empty args across three dispatch paths
resource: agentmemory://observation/obs_mt4ix71o_a7a1c5b30604
tags: ["slash command dispatch", "quick_commands exec", "shlex.quote shell quoting", "asyncio create_subprocess_shell", "positional parameter injection", "Hermes gateway", "fileread"]
timestamp: 2026-08-22T15:19:04.425308+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Read the first 40 lines of the hermes-slash-command-dispatch skill. It documents a bug where Hermes quick_commands type: exec slash commands receive empty args because the dispatch layer never injects the user's typed prompt into the shell command. The skill covers three dispatch paths (gateway/run.py HTTP/WS plus two more) and prescribes substituting $1/$@ with shlex.quote(user_args) from the event. Only the first path's details were visible before truncation.

## Facts
- Skill file path: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md (168 lines total, 7877 bytes)
- Skill name: hermes-slash-command-dispatch, version 1.0.0, author Hermes Agent, license MIT, platforms macos/linux
- Purpose: fix Hermes slash commands (/optimize, /classify, /route, /action, /am, custom quick_commands) that run but receive empty args
- Symptoms: scripts receive empty argv or literal quote characters; works from terminal but fails via slash handler
- Root cause: dispatch layer does not pass user's typed args into configured shell command
- Three dispatch paths must all be patched: gateway/run.py (Gateway HTTP/WS), plus two others (content truncated at line 40)
- gateway/run.py path: file ~/.hermes/hermes-agent/gateway/run.py, search create_subprocess_shell near quick_commands; runs exec_cmd via asyncio.create_subprocess_shell
- Bug: exec_cmd passed verbatim so $1/$@ expand to nothing; user prompt from event.get_command_args() never injected
- Fix: substitute $1/$@ in exec_cmd with shlex.quote(user_args) before create_subprocess_shell
- Tags: hermes, slash-command, dispatch, quick_commands, exec, shlex, shell-quoting

## Concepts
- slash command dispatch
- quick_commands exec
- shlex.quote shell quoting
- asyncio create_subprocess_shell
- positional parameter injection
- Hermes gateway

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_

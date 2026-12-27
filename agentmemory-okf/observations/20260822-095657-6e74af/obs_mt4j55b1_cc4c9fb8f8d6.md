---
type: FileRead
title: Read Hermes slash-command dispatch skill (lines 41-70)
description: Profile-specific quick_commands and first two exec dispatch paths
resource: agentmemory://observation/obs_mt4j55b1_cc4c9fb8f8d6
tags: ["Hermes quick_commands", "shell argument substitution", "dispatch paths", "fileread"]
timestamp: 2026-08-22T15:25:15.418844+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

The read continued the skill documentation, covering profile-specific quick_command configuration and two of the three dispatch paths. It identifies a concrete gateway bug where user args are never injected into the shell command, with the corresponding shlex.quote substitution fix.

## Facts
- A quick_command defined in one profile's config does not exist in another profile; missing blocks must be added to each profile's config.yaml.
- Scripts can be shared across profiles via absolute ~/.hermes/... paths.
- Hermes has three code paths for executing quick_commands type: exec; all must substitute $1/$@ with user args.
- gateway/run.py handles gateway HTTP/WS dispatch using asyncio.create_subprocess_shell(exec_cmd, ...), and currently passes exec_cmd verbatim so $1/$@ expand to nothing.
- gateway/run.py fix is to substitute $1/$@ in exec_cmd with shlex.quote(user_args) from event.get_command_args().
- cli.py handles direct CLI dispatch using subprocess.run(exec_cmd, shell=True, ...).

## Concepts
- Hermes quick_commands
- shell argument substitution
- dispatch paths

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 3 · Confidence: 1_

---
type: FileRead
title: Read SKILL.md documentation about shell quoting bug
description: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md
resource: agentmemory://observation/obs_muuquxid_dc0d618137ac
tags: ["shell quoting", "shlex.quote", "config.yaml command execution", "fileread"]
timestamp: 2026-10-05T04:22:58.593599+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

Read portion of SKILL.md documentation explaining a subtle shell quoting bug where config.yaml wraps $1 in double quotes. The documentation contrasts this with a naive Python fix using shlex.quote() that produces single-quoted output, highlighting why the fix may work in testing but fail in production. This is relevant to command execution behavior in the hermes-slash-command-dispatch skill.

## Facts
- Read lines 125-144 of SKILL.md (total 302 lines, 22589 bytes, truncated)
- config.yaml wraps $1 in double quotes under quick_commands.optimize.command
- Naive fix uses exec_cmd.replace("$1", shlex.quote(user_args))
- shlex.quote("my prompt here") produces single-quoted 'my prompt here'
- Hint suggests continuing at offset=145

## Concepts
- shell quoting
- shlex.quote
- config.yaml command execution

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 3 · Confidence: 1_

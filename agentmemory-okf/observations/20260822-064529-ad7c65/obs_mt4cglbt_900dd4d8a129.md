---
type: discovery
title: Quoting bug in quick command $1 substitution leaves shell quotes in argument
description: slash_worker cli.process_command path for /optimize quick command
resource: agentmemory://observation/obs_mt4cglbt_900dd4d8a129
tags: ["shell quoting", "shlex.quote", "quick commands", "slash command dispatch", "discovery"]
timestamp: 2026-08-22T12:18:12.085265+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 7
confidence: 1
---
# Summary

Traced the /optimize quick command execution flow. The slash.exec path correctly rejects /optimize as a skill command (error 4018), and command.dispatch correctly resolves it in qcmds. However, the cli.py process_command path used by slash_worker has a quoting bug: the config wraps $1 in double quotes, and replace() leaves those double quotes around the shlex.quote()-produced single-quoted value. This causes the Python script to receive the single quotes as literal characters in its argument.

## Facts
- Config command is: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" (double-quoted $1)
- cli.process_command substitutes via exec_cmd.replace("$1", shlex.quote(user_args))
- Result becomes: optimize.py "'hermes update show warnings...'" (double quotes around single-quoted string)
- Shell parses double quotes, treating inner single quotes as literal characters
- optimize.py receives argv[1] including the literal single quotes: 'hermes update...'
- slash.exec rejects /optimize (error 4018) because get_skill_commands() includes quick_commands
- command.dispatch path correctly resolves optimize in qcmds and substitutes $1

## Concepts
- shell quoting
- shlex.quote
- quick commands
- slash command dispatch

## Files
- `cli.py`
- `~/.hermes/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 7 · Confidence: 1_

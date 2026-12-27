---
type: FileRead
title: Read SKILL.md lines 125-144 about shell quoting bug
description: hermes-slash-command-dispatch skill documentation
resource: agentmemory://observation/obs_mtlm5kw1_90d148db3185
tags: ["shell quoting", "shlex.quote", "config.yaml quick_commands", "hermes-slash-command-dispatch", "fileread"]
timestamp: 2026-09-03T14:21:39.453283+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Read lines 125-144 of the hermes-slash-command-dispatch SKILL.md, which documents a subtle shell quoting bug. The config wraps $1 in double quotes, and a naive Python fix using shlex.quote() produces single-quoted arguments that appear safe in testing but fail in production when combined with the existing double quotes in the config.

## Facts
- File path: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md
- Read offset 125, limit 20; file has 251 total lines, truncated, continue at offset 145
- config.yaml wraps $1 in double quotes: command: python3 ... "$1" with type: exec
- Naive fix exec_cmd.replace("$1", shlex.quote(user_args)) produces single-quoted output like 'my prompt here'
- Documented as a subtle bug that passes testing but fails in production due to quoting mismatch

## Concepts
- shell quoting
- shlex.quote
- config.yaml quick_commands
- hermes-slash-command-dispatch

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 4 · Confidence: 1_

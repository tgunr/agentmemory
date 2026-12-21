---
type: CommandRun
title: Shell quoting bug passes literal single quotes into optimize.py argv
description: Verified via Python simulation of cli.py argument construction
resource: agentmemory://observation/obs_mt4e2iqr_86650a8ac7ab
tags: ["shell quoting", "shlex.quote", "command-line argument passing", "argv parsing bug", "commandrun"]
timestamp: 2026-08-22T13:03:14.783444+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

A Python simulation confirmed that cli.py's argument construction causes shlex.quote()'s single quotes to be passed literally as part of argv[1] to optimize.py, because single quotes are literal inside double quotes. The receiving script gets the argument with surrounding quote characters included (53 chars instead of 49), which would cause incorrect parsing. This is a shell quoting/escaping bug in how user arguments are forwarded to the classify script.

## Facts
- config_cmd template: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"
- exec_cmd after shlex.quote replacement: ...optimize.py "'hermes update show warnings, should i be concerned?'"
- argv[1] received by target script: "'hermes update show warnings, should i be concerned?'" (53 characters)
- argv[1] has leading single quote: True; trailing single quote: True
- Single quotes from shlex.quote() are treated as literal characters inside double quotes by the shell
- Command exit code: 0, no stderr

## Concepts
- shell quoting
- shlex.quote
- command-line argument passing
- argv parsing bug

## Files
- `/Users/davec/.hermes/hermes-agent`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_

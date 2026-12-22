---
type: CommandRun
title: Shell $1 quoting bug reproduced and fixed
description: Python demonstration of replace('$1') vs replace('"$1"') in a command template
resource: agentmemory://observation/obs_mt4etank_64c3cff32255
tags: ["Shell quoting and shlex.quote", "Command template string replacement bug", "Safe shell argument passing", "commandrun"]
timestamp: 2026-08-22T13:24:04.012543+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

A Python test reproduced a shell-quoting bug where replacing only $1 in a command template left the double quotes intact, causing shlex.quoted user input to be printed with extra surrounding quotes. Replacing the entire "$1" (including quotes) with shlex.quote(user_args) produces the correct unquoted argument. This matters for safe argument passing in the Hermes classify optimize script.

## Facts
- Command template: python3 /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"
- User args: hermes update show warnings, should i be concerned?
- Buggy replace('$1') leaves surrounding double quotes, output: "'hermes update show warnings, should i be concerned?'"
- Fixed replace('"$1"') removes quotes properly, output: 'hermes update show warnings, should i be concerned?'
- optimize.py exists at /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py

## Concepts
- Shell quoting and shlex.quote
- Command template string replacement bug
- Safe shell argument passing

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_

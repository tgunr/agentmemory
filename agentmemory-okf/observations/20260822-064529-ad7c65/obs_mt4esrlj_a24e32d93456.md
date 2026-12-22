---
type: CommandRun
title: Demonstrated CLI argument quoting bug and fix
description: Python terminal script comparing buggy vs fixed replacement of "$1" in shell commands
resource: agentmemory://observation/obs_mt4esrlj_a24e32d93456
tags: ["CLI argument quoting", "shlex.quote", "Shell command substitution bug", "commandrun"]
timestamp: 2026-08-22T13:23:39.316441+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

A diagnostic script was run to prove that replacing only `$1` in a shell command template leaves double quotes around the substituted argument, causing malformed shell input. Replacing the entire `\"$1\"` including quotes produces correctly quoted arguments. Both commands failed due to an unrelated path error, but the stdout/stderr clearly show the quoting difference between buggy and fixed behavior.

## Facts
- Buggy code replaces only `\$1`, leaving surrounding double quotes: produces `"'hermes update show warnings, should i be concerned?'"`
- Fixed code replaces `\"$1\"` entirely including quotes: produces `'hermes update show warnings, should i be concerned?'`
- User args: `hermes update show warnings, should i be concerned?` passed through shlex.quote
- Both test commands failed to open the temp script due to malformed path concatenation (not related to the quoting bug)
- Referenced script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Buggy implementation lives in cli.py per the test comments

## Concepts
- CLI argument quoting
- shlex.quote
- Shell command substitution bug

## Files
- `/Users/davec/.hermes/hermes-agent`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `cli.py`

_Importance: 5 · Confidence: 1_

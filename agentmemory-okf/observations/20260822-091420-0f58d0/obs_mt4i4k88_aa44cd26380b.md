---
type: Error
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage create action for hermes-slash-command-dispatch rejected
resource: agentmemory://observation/obs_mt4i4k88_aa44cd26380b
tags: ["Hermes slash-command dispatch", "quick_commands exec substitution", "shlex.quote quote-nesting", "create_subprocess_shell", "skill description length limit", "error"]
timestamp: 2026-08-22T14:56:48.485670+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A skill_manage create call for hermes-slash-command-dispatch was rejected because its 81-character description exceeded the 60-character system-prompt budget. The skill documents a Hermes slash-command dispatch bug where $1/$@ in quick_commands exec commands are not substituted with user args across three code paths, plus a quote-nesting pitfall when shlex.quote output is placed inside pre-existing double quotes in config.yaml.

## Facts
- Skill name: hermes-slash-command-dispatch, version 1.0.0, author Hermes Agent, license MIT
- Error: Description is 81 chars — new skills must fit the 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates longer descriptions to 57 chars + '...', destroying the routing signal
- Three Hermes dispatch paths must be patched for $1/$@ substitution: gateway/run.py, cli.py, tui_gateway/methods_tools.py
- Quote-nesting pitfall: shlex.quote produces single quotes but config wraps $1 in double quotes, yielding '"args"'
- Files involved: ~/.hermes/hermes-agent/gateway/run.py, ~/.hermes/hermes-agent/cli.py, ~/.hermes/hermes-agent/tui_gateway/methods_tools.py

## Concepts
- Hermes slash-command dispatch
- quick_commands exec substitution
- shlex.quote quote-nesting
- create_subprocess_shell
- skill description length limit

## Files
- `~/.hermes/hermes-agent/gateway/run.py`
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

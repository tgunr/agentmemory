---
type: CommandRun
title: Skill command scan: classify/optimize/route not found
description: Ran scan_skill_commands() in Hermes develop profile to check for expected slash commands
resource: agentmemory://observation/obs_mt4ifmc8_455397f91e6b
tags: ["skill command scanning", "Hermes agent command registration", "commandrun"]
timestamp: 2026-08-22T15:05:24.438145+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A diagnostic Python command was run in the Hermes agent develop environment to check whether the skill scanner registers the slash commands /classify, /optimize, and /route. The scan_skill_commands() function returned all three as absent, suggesting these expected skill commands are not currently discovered or registered in the develop profile.

## Facts
- Command executed in ~/.hermes/hermes-agent with HERMES_HOME=~/.hermes/profiles/develop using venv/bin/python
- /classify: NOT in skill scanner
- /optimize: NOT in skill scanner
- /route: NOT in skill scanner
- Exit code: 0, no error
- HERMES_HOME override applied via hermes_constants.set_hermes_home_override

## Concepts
- skill command scanning
- Hermes agent command registration

## Files
- `agent.skill_commands`
- `~/.hermes/hermes-agent`
- `~/.hermes/profiles/develop`

_Importance: 5 · Confidence: 1_

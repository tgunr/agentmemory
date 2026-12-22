---
type: CommandRun
title: Verified existence of Hermes agent scripts
description: Ran in ~/.hermes/hermes-agent with HERMES_HOME=~/.hermes/profiles/develop
resource: agentmemory://observation/obs_mt4if5ht_5f203f708cee
tags: ["Hermes agent", "script existence check", "HERMES_HOME", "autonomous-ai-agents", "Python venv", "commandrun"]
timestamp: 2026-08-22T15:05:02.606834+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

A Python one-liner verified that four scripts referenced by the default Hermes config exist on the filesystem. All paths under ~/.hermes/skills/autonomous-ai-agents/ and ~/.hermes/scripts/ returned True, confirming the develop profile's script dependencies are present.

## Facts
- Command checked four script paths using pathlib.Path.expanduser().exists()
- router.py exists: True
- classify.py exists: True
- optimize.py exists: True
- action.py exists: True
- Exit code was 0 with no error output
- HERMES_HOME override set to ~/.hermes/profiles/develop via hermes_constants.set_hermes_home_override

## Concepts
- Hermes agent
- script existence check
- HERMES_HOME
- autonomous-ai-agents
- Python venv

## Files
- `~/.hermes/hermes-agent`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/.hermes/scripts/action.py`

_Importance: 3 · Confidence: 1_

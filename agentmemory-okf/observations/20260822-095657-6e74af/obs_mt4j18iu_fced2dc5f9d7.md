---
type: CommandRun
title: Inspected Hermes CLI quick commands configuration
description: Loaded config via hermes_cli.config.load_config and printed quick_commands entries
resource: agentmemory://observation/obs_mt4j18iu_fced2dc5f9d7
tags: ["Hermes CLI quick commands", "hermes_cli.config.load_config", "command configuration inspection", "commandrun"]
timestamp: 2026-08-22T15:22:12.963025+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A Python snippet loaded the Hermes CLI configuration and printed the type and truncated command for each quick command. All five entries are valid exec-type commands, with route/classify/optimize pointing to autonomous-ai-agents skills and am/action pointing to local scripts. This confirms the quick command registry is populated and executable.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent with HERMES_HOME=~/.hermes
- Five quick commands are configured: route, classify, optimize, am, action
- route maps to exec: python3 ~/.hermes/skills/autonomous-ai-agents/model-selectio
- classify maps to exec: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scrip
- optimize maps to exec: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scrip
- am maps to exec: python3 ~/.hermes/scripts/am.py "$@"
- action maps to exec: python3 ~/.hermes/scripts/action.py "$1"
- Command exited with code 0 and no errors

## Concepts
- Hermes CLI quick commands
- hermes_cli.config.load_config
- command configuration inspection

## Files
- `/Users/davec/.hermes/hermes-agent`
- `hermes_cli.config`

_Importance: 5 · Confidence: 1_

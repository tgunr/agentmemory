---
type: CommandRun
title: Hermes quick_commands config inspected via terminal
description: Read /Users/davec/.hermes/config.yaml to list quick command definitions
resource: agentmemory://observation/obs_mtokcde6_c03f9a89b185
tags: ["Hermes quick_commands", "YAML config", "autonomous-ai-agents classify skill", "commandrun"]
timestamp: 2026-09-05T15:54:15.434323+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A python one-liner loaded the Hermes YAML config and printed the quick_commands entries for classify, optimize, apply, and apply-show. The output shows apply and apply-show both delegate to optimize.py with --apply-last and --last flags respectively, rather than using separate scripts.

## Facts
- classify: command='python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1"', type='exec'
- optimize: command='python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"', type='exec'
- apply: command='python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py --apply-last', type='exec', description='Apply last /optimize suggestion'
- apply-show: command='python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py --last', type='exec', description='Show last /optimize suggestion (safe, no apply)'
- Config file path: /Users/davec/.hermes/config.yaml
- Exit code: 0, no error

## Concepts
- Hermes quick_commands
- YAML config
- autonomous-ai-agents classify skill

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_

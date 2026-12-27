---
type: CommandRun
title: Inspected quick_commands and backend processes
description: Hermes config and skill checks
resource: agentmemory://observation/obs_mtlm2yr9_54fada4708be
tags: ["quick_commands configuration", "skill registration", "process inspection", "commandrun"]
timestamp: 2026-09-03T14:19:37.455039+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic shell command to check for orphan backend processes, list apply-related quick_commands in root and default profile configs, and verify skill registration. Found apply and apply-show commands in root config but no matching registered skills and no orphan processes.

## Facts
- No orphan 'serve --isolated' backend processes found
- Root quick_commands defines 'apply' running optimize.py --app and 'apply-show' running optimize.py --las
- Profiles/default config has no matching apply quick_commands
- No registered skills matching 'apply' or 'apply-show' found under ~/.hermes/skills

## Concepts
- quick_commands configuration
- skill registration
- process inspection

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_

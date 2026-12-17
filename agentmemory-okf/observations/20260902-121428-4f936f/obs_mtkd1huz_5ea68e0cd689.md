---
type: CommandRun
title: Configure Hermes quick_commands.apply
description: Setting up a custom command to apply optimization suggestions
resource: agentmemory://observation/obs_mtkd1huz_5ea68e0cd689
tags: ["CLI configuration", "quick commands", "automation scripts", "hermes config", "commandrun"]
timestamp: 2026-09-02T17:18:46.182456+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 5
confidence: 1
---
# Summary

The user configured a new quick command named 'apply' in the Hermes CLI. This command executes a specific python script to apply the most recent optimization suggestion, streamlining the workflow for autonomous AI agent classifications.

## Facts
- Command set to: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py --apply-last
- Command type set to: exec
- Description set to: Apply the saved /optimize suggestion
- Config file updated: /Users/davec/.hermes/config.yaml

## Concepts
- CLI configuration
- quick commands
- automation scripts
- hermes config

## Files
- `/Users/davec/.hermes/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_

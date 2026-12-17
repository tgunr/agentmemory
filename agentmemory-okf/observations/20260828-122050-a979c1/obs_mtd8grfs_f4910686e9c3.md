---
type: CommandRun
title: Verify hermes quick_command configuration
description: Checking the 'pu' quick command definition in hermes config
resource: agentmemory://observation/obs_mtd8grfs_f4910686e9c3
tags: ["quick commands", "shell alias", "hermes config", "productivity scripts", "commandrun"]
timestamp: 2026-08-28T17:36:17.125774+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 3
confidence: 1
---
# Summary

The user executed a command to verify the mapping of the 'pu' shortcut in the hermes configuration. The check confirmed that 'pu' correctly triggers the projects.py script with a positional argument.

## Facts
- The 'pu' quick command is configured as an 'exec' type
- Command: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use "$1"
- Configuration source: /Users/davec/.hermes/profiles/cc/config.yaml

## Concepts
- quick commands
- shell alias
- hermes config
- productivity scripts

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Configured Hermes quick_commands.apply-show exec shortcut
description: Set command, type, and description for apply-show in hermes config
resource: agentmemory://observation/obs_mtkdjj4n_4f19649c0d7b
tags: ["Hermes CLI configuration", "quick_commands exec shortcut", "optimize.py script execution", "commandrun"]
timestamp: 2026-09-02T17:32:47.637896+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 4
confidence: 1
---
# Summary

The user configured a Hermes quick command named apply-show that runs an optimization script with the --last flag to display saved suggestions without applying them. Three config values were set via hermes config set --force and persisted to /Users/davec/.hermes/config.yaml. This creates an exec-type shortcut for reviewing optimization suggestions non-destructively.

## Facts
- Set quick_commands.apply-show.command to "python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py --last"
- Set quick_commands.apply-show.type to "exec"
- Set quick_commands.apply-show.description to "Show the saved /optimize suggestion without applying"
- All changes written to /Users/davec/.hermes/config.yaml using --force flag
- Exit code 0, all three config set operations succeeded

## Concepts
- Hermes CLI configuration
- quick_commands exec shortcut
- optimize.py script execution

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_

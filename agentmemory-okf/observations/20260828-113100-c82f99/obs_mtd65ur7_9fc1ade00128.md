---
type: CommandRun
title: Project detection reports no matching project
description: Ran projects.py detect via terminal
resource: agentmemory://observation/obs_mtd65ur7_9fc1ade00128
tags: ["project detection", "CLI tool", "Python script", "workspace configuration", "commandrun"]
timestamp: 2026-08-28T16:31:48.976505+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 3
confidence: 1
---
# Summary

The project detection script was invoked to identify the current project context, but reported that the current working directory does not match any registered project. The command completed successfully with exit code 0 and no error output.

## Facts
- Command: python3 ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py detect
- Output: (cwd does not match any registered project)
- Exit code: 0
- Error: null

## Concepts
- project detection
- CLI tool
- Python script
- workspace configuration

## Files
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Project tree listing via projects.py script
description: Ran projects.py tree to view Hermes project registry
resource: agentmemory://observation/obs_mtd6fwp6_1cf4cf3d577c
tags: ["project registry", "CLI tool", "project tree view", "commandrun"]
timestamp: 2026-08-28T16:39:38.055010+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 3
confidence: 1
---
# Summary

The projects.py tree command was executed to list project statuses from the Hermes productivity registry. The output reveals a hierarchical project structure where uv is a parent project with three maintenance/printing sub-projects, while USPIS, Aspire, and epoxy are standalone active projects.

## Facts
- Command: python3 ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py tree
- Output shows 4 top-level projects: USPIS [plaque], Aspire [software], uv [uv], epoxy [resin]
- Project uv has 3 sub-projects: eufy-e1-magenta [printer-maintenance], coins [uv-printing], eufy [uv-printing]
- Status legend: ●active ◐paused ✓completed ✗archived
- Registry file path: /Users/davec/.hermes/profiles/cc/projects.yaml
- Exit code: 0, no error

## Concepts
- project registry
- CLI tool
- project tree view

## Files
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/cc/projects.yaml`

_Importance: 3 · Confidence: 1_

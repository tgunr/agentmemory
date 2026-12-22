---
type: CommandRun
title: Project tree listing via projects.py script
description: Terminal command displaying hierarchical project registry
resource: agentmemory://observation/obs_mtd65u8s_a6c3330fa9f7
tags: ["project registry", "project tree", "CLI tool", "YAML registry", "commandrun"]
timestamp: 2026-08-28T16:31:48.313989+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 3
confidence: 1
---
# Summary

The terminal ran a Python script to display a tree of projects from a YAML-based registry. The output shows three top-level projects, with the uv project containing three sub-projects under printer-maintenance and uv-printing categories. The command completed successfully, providing a read-only view of the project hierarchy.

## Facts
- Command executed: python3 ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py tree
- Exit code: 0, no error
- Top-level projects: USPIS [plaque], Aspire [software], uv [uv]
- uv subprojects: eufy-e1-magenta [printer-maintenance], coins [uv-printing], eufy [uv-printing]
- Status legend: ●active ◐paused ✓completed ✗archived
- Registry file path: /Users/davec/.hermes/profiles/cc/projects.yaml

## Concepts
- project registry
- project tree
- CLI tool
- YAML registry

## Files
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/cc/projects.yaml`

_Importance: 3 · Confidence: 1_

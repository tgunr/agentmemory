---
type: CommandRun
title: Listed project tree from projects.py registry
description: Ran `projects.py tree` to view all projects and subprojects in projects.yaml
resource: agentmemory://observation/obs_mtd787wg_f45a7513f33a
tags: ["project registry", "project tree CLI", "hermes skills", "project management", "YAML configuration", "commandrun"]
timestamp: 2026-08-28T17:01:38.942286+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 3
confidence: 1
---
# Summary

Invoked the projects skill script to render the hierarchical project tree from the user's projects.yaml registry. The output shows four top-level projects (USPIS, Aspire, uv, epoxy) with subprojects nested under uv and epoxy, all currently active. This establishes the project inventory and registry path for future project-management operations.

## Facts
- Command: python3 ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py tree
- Exit code 0, no errors
- Top-level projects: USPIS [plaque], Aspire [software], uv [uv], epoxy [resin]
- uv children: eufy-e1-magenta [printer-maintenance], coins [uv-printing], eufy [uv-printing]
- epoxy children: self-leveling-bed [resin], Texas 3 Color [resin], mold-design [resin]
- Status legend: ●active ◐paused ✓completed ✗archived
- Registry file location: /Users/davec/.hermes/profiles/cc/projects.yaml
- All listed projects display the ● (active) marker

## Concepts
- project registry
- project tree CLI
- hermes skills
- project management
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/cc/projects.yaml`
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 3 · Confidence: 1_

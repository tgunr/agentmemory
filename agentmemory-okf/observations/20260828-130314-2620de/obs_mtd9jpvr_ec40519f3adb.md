---
type: FileRead
title: Viewed "projects" skill definition
description: Generic per-profile project registry skill (v1.0.0)
resource: agentmemory://observation/obs_mtd9jpvr_ec40519f3adb
tags: ["project registry", "per-profile data", "hierarchical projects", "session linking", "fileread"]
timestamp: 2026-08-28T18:06:34.692639+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

Loaded the projects skill documentation. It describes a per-profile YAML project registry with a Python manager script, slash-command entry point, and support for hierarchical projects, filtering, archiving, and session linking.

## Facts
- Skill "projects" manages a per-profile project registry stored in ~/.hermes/projects.yaml (or ~/.hermes/profiles/<name>/projects.yaml), overridable via $HERMES_PROJECT_FILE.
- All operations run through python3 ~/.hermes/skills/productivity/projects/scripts/projects.py.
- Supports /projects slash command with subcommands: list, tree, create, move, show, delete, and others; free-form phrasing works.
- Projects support hierarchy/nesting, re-parenting with folder sync, status/category/tag filtering, archiving, notes, and session linking.
- Related skills: hermes-workspace-context, hermes-agent.

## Concepts
- project registry
- per-profile data
- hierarchical projects
- session linking

## Files
- `~/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 3 · Confidence: 1_

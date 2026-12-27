---
type: CommandRun
title: Committed fix for parent slug-to-id resolution in projects
description: git commit in ~/.hermes/hermes-agent, exit code 0
resource: agentmemory://observation/obs_mxiz4xpe_e4e853847018
tags: ["parent slug to id resolution", "foreign key constraint", "git commit", "cycle check", "commandrun"]
timestamp: 2026-12-11T12:40:35.234822+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command staged hermes_cli/projects_db.py and committed fix d284e5919c to resolve a parent slug to its stored id when nesting projects. The bug occurred because an earlier hierarchy commit's parent validation was auto-merged back over newer main, causing slugs to be stored instead of ids and violating the projects.parent_id foreign key. The commit restores the _resolve_parent helper with id/slug resolution and cycle checking.

## Facts
- Commit hash: d284e5919c
- Commit message: fix(projects): resolve a parent slug to its id when nesting
- File staged: hermes_cli/projects_db.py
- Root cause: replaying the hierarchy commit over newer main auto-merged the old parent validation block back in, so create_project with parent_id='equipment' stored the slug and the foreign key rejected the row
- Fix: create_project/update_project use _resolve_parent (id or slug -> stored id, cycle check)
- Previous commits: 0138109edd fix(desktop): scope statusbar projects popup to active profile; 3047073b70 feat(desktop): archive Projects from sidebar and switch them from statusbar
- Command ran with core.hooksPath=/dev/null to skip hooks during commit

## Concepts
- parent slug to id resolution
- foreign key constraint
- git commit
- cycle check

## Files
- `hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_

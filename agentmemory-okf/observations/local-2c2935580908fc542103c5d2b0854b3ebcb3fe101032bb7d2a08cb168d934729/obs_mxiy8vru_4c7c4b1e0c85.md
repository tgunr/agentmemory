---
type: CommandRun
title: Inspected git history of projects_db.py for parent_id logic
description: Ran git show d32cea51ac on hermes_cli/projects_db.py to examine nested project parent handling
resource: agentmemory://observation/obs_mxiy8vru_4c7c4b1e0c85
tags: ["nested project hierarchy", "parent_id resolution", "hermes_cli/projects_db.py", "commandrun"]
timestamp: 2026-12-11T12:15:39.738266+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

Inspected historical version of projects_db.py to understand how nested project parent_id is stored and validated. The code shows a _resolve_parent helper that converts id-or-slug input into a stored parent id, with guards against self-parenting and descendant cycles, and cascades children upward on parent deletion.

## Facts
- Command executed in ~/.hermes/hermes-agent against git commit d32cea51ac
- File inspected: hermes_cli/projects_db.py
- Schema: parent_id TEXT REFERENCES projects(id) stored as project id, not slug
- New _resolve_parent(conn, parent, child_id) function resolves parent by id or slug and rejects self-parenting and cycles
- CREATE and UPDATE project RPCs accept parent_id as id or slug; empty string unparents
- Deleting a parent moves its children up a level
- CLI commands: hermes project create --parent, hermes project set-parent, nested list/show
- Command exit code 0, no error

## Concepts
- nested project hierarchy
- parent_id resolution
- hermes_cli/projects_db.py

## Files
- `hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_

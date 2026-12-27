---
type: FileRead
title: Read projects.py create/update command logic
description: Lines 212 onward of the projects CLI script
resource: agentmemory://observation/obs_mtd6i03l_3e3c86203efd
tags: ["project registry CLI", "workspace path resolution", "Python argparse command handlers", "fileread"]
timestamp: 2026-08-28T16:41:15.775131+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 4
confidence: 1
---
# Summary

The observed section implements project creation and partial updates for the projects registry. Creation derives a filesystem workspace path from explicit input, parent hierarchy, or profile-aware defaults, then scaffolds that workspace. Update validates parent references and applies selected metadata changes.

## Facts
- cmd_create rejects duplicate project names and missing parents.
- Path resolution uses explicit --path, then parent-derived nested path, then a default workspace root.
- Default root prefers HERMES_PROJECTS_ROOT, then /Volumes/AI/<profile>/workspace if present, otherwise ~/.hermes-based workspace.
- Created projects are scaffolded via _scaffold_workspace and added to project_order.
- cmd_update modifies description, category, status, tags, and parent with validation.

## Concepts
- project registry CLI
- workspace path resolution
- Python argparse command handlers

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_

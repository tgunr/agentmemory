---
type: FileRead
title: Read tui_gateway/methods_projects.py lines 60-135
description: Project gateway methods and mutator registration helpers
resource: agentmemory://observation/obs_mxyhb89p_5fbf30ec20d0
tags: ["project management gateway", "method registration pattern", "Python", "fileread"]
timestamp: 2026-12-22T09:05:54.589333+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

Inspected the project management gateway layer. It wraps project DB operations behind registered methods, including CRUD, folder management, active-project selection, and cwd-based project lookup.

## Facts
- File tui_gateway/methods_projects.py, lines 60-135
- Helper _pick(params, *keys) extracts named params into a dict
- _register_project_mutator registers a projects.<suffix> method that resolves params id (default 5062), calls pdb.<fn_name>, returns refreshed project
- Registered mutators: update (name/description/icon/color/board_slug), add_folder (label/is_primary), remove_folder, set_primary
- Methods defined: projects.list, projects.get, projects.create, projects.archive, projects.delete, projects.set_active, projects.for_cwd
- projects.create accepts name, folders, slug, primary_path, description, icon, color, board_slug; sets active when use is truthy
- projects.archive toggles restore vs archive based on restore param
- projects.set_active sets active id or None when id missing

## Concepts
- project management gateway
- method registration pattern
- Python

## Files
- `tui_gateway/methods_projects.py`

_Importance: 3 · Confidence: 1_

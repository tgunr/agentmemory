---
type: CommandRun
title: Project CLI and Data Model Exploration
description: Investigating project creation arguments and parent/ID relationships
resource: agentmemory://observation/obs_mwwkp9qy_5651ebef99c8
tags: ["CLI argument parsing", "project management schema", "argparse", "commandrun"]
timestamp: 2026-11-25T20:25:33.850831+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user executed a complex grep/ls command to map out the project management logic across the CLI, frontend, and database layers. This was done to understand how projects are initialized and how they relate to parent entities, though 'parent_id' was not found in the searched files.

## Facts
- hermes_cli/projects_cmd.py defines project commands: create, list, add, remove-folder, rename, set-primary, use, and bind-board.
- The 'create' command accepts 'name', 'folders', '--slug', '--primary', and '--board'.
- The current git branch is 'update_hermes_0234'.
- Grep searches for 'parent_id' in projects_db.py and methods_projects.py returned zero matches.

## Concepts
- CLI argument parsing
- project management schema
- argparse

## Files
- `hermes_cli/projects_cmd.py`
- `apps/desktop/src/app/chat/sidebar/project-dialog.tsx`
- `apps/desktop/src/store/projects.ts`
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_projects.py`

_Importance: 5 · Confidence: 1_

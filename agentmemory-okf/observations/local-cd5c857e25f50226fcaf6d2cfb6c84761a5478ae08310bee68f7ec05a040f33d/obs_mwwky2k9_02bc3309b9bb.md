---
type: FileRead
title: Read hermes_cli/projects_cmd.py
description: Inspecting the project management CLI implementation
resource: agentmemory://observation/obs_mwwky2k9_02bc3309b9bb
tags: ["CLI subcommand tree", "multi-folder workspaces", "argparse", "kanban board binding", "fileread"]
timestamp: 2026-11-25T20:32:24.441549+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The user read the first 260 lines of the projects command implementation to understand how the Hermes CLI handles multi-folder workspace management and project state.

## Facts
- The CLI manages 'Projects', which are multi-folder workspaces.
- Projects can be bound to kanban boards to provide deterministic worktree and branch conventions.
- Command structure includes: create, list (ls), show, add-folder, remove-folder, rename, set-primary, use, archive, restore, and bind-board.
- Projects support slugs, descriptions, icons, colors, and primary repository designation.

## Concepts
- CLI subcommand tree
- multi-folder workspaces
- argparse
- kanban board binding

## Files
- `hermes_cli/projects_cmd.py`

_Importance: 4 · Confidence: 1_

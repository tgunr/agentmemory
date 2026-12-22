---
type: CommandRun
title: Hermes project CLI help retrieved
description: Terminal command hermes project --help executed successfully
resource: agentmemory://observation/obs_mxyhbnyk_f087e93e88b9
tags: ["CLI help", "project management", "kanban board binding", "workspace grouping", "commandrun"]
timestamp: 2026-12-22T09:06:14.924794+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

The terminal invoked hermes project --help to inspect the project management subcommand set. The command completed without error, revealing options for project creation, listing, renaming, archiving, restoration, and kanban board binding. This establishes the CLI surface for organizing desktop sessions and task worktrees per profile.

## Facts
- Executed command: hermes project --help 2>&1 | head -50
- Exit code: 0; duration: 1344 ms; status: ok
- Subcommands: create, list (ls), show, add-folder, remove-folder, rename, set-primary, use, archive, restore, bind-board
- Projects are per-profile, human-named workspaces spanning multiple folders or repos
- Binding a project to a kanban board enables deterministic worktree and branch convention

## Concepts
- CLI help
- project management
- kanban board binding
- workspace grouping

_Importance: 2 · Confidence: 1_

---
type: discovery
title: Discovery of hermes project and CLI implementation
description: Searching for project management commands and related test files
resource: agentmemory://observation/obs_mwwl1s3y_0e3f74e969e1
tags: ["CLI command routing", "workspace management", "kanban board binding", "hermes project", "discovery"]
timestamp: 2026-11-25T20:35:17.518293+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user executed a multi-purpose grep and ls command to map out the 'project' functionality within the Hermes CLI. This revealed the documentation structure, the Python command routing logic, and the existing test suite for project-related features.

## Facts
- The `hermes project` command manages multi-folder workspaces (projects).
- Key subcommands include `create`, `list`, `set-primary`, `bind-board`, and `use`.
- CLI implementation is routed through `hermes_cli.projects_cmd` via `_forward_command` in `main.py`.
- Relevant tests include `test_kanban_board_project.py`, `test_kanban_project_link.py`, and `test_projects_cli.py`.

## Concepts
- CLI command routing
- workspace management
- kanban board binding
- hermes project

## Files
- `website/docs/reference/cli-commands.md`
- `hermes_cli/main.py`
- `hermes_cli/projects_cmd.py`
- `tests/hermes_cli/test_kanban_board_project.py`
- `tests/hermes_cli/test_kanban_project_link.py`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Explored project CLI module structure and line counts
description: Ran wc -l and grep on hermes-agent project management files
resource: agentmemory://observation/obs_mxyhasaq_7f224d187141
tags: ["argparse subparsers CLI structure", "project management command pattern", "hermes_cli projects_cmd", "commandrun"]
timestamp: 2026-12-22T09:05:33.890473+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A terminal command counted lines across three project-related Python files and extracted function/argparse definitions from projects_cmd.py. This revealed the CLI structure for project management operations and the codebase size, useful for understanding how project commands are wired to database and TUI gateway layers.

## Facts
- Command ran in ~/.hermes/hermes-agent
- hermes_cli/projects_cmd.py: 241 lines
- hermes_cli/projects_db.py: 625 lines
- tui_gateway/methods_projects.py: 518 lines
- Total lines across three files: 1384
- projects_cmd.py defines build_parser() and projects_command() entry points
- CLI subcommands include: create, list, add, remove-folder, rename, set-primary, use, bind-board
- Internal helper functions include _cmd_create, _cmd_list, _cmd_show, _cmd_add_folder, _cmd_remove_folder, _cmd_rename, _cmd_set_primary, _cmd_use, _cmd_bind_board

## Concepts
- argparse subparsers CLI structure
- project management command pattern
- hermes_cli projects_cmd

## Files
- `hermes_cli/projects_cmd.py`
- `hermes_cli/projects_db.py`
- `tui_gateway/methods_projects.py`

_Importance: 4 · Confidence: 1_

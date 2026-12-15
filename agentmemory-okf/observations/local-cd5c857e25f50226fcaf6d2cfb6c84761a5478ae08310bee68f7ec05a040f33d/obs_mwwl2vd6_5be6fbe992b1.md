---
type: CommandRun
title: Search for project management implementation details
description: Grep and sed usage to inspect CLI commands, docs, and test files
resource: agentmemory://observation/obs_mwwl2vd6_5be6fbe992b1
tags: ["CLI subcommand pattern", "Project management workspace", "argparse subparser dispatch", "hermes project", "commandrun"]
timestamp: 2026-11-25T20:36:08.394608+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The agent searched for usages of the term "parent" and inspected documentation and test files to understand the `hermes project` CLI structure and its corresponding test implementations. This provides context on how projects are managed and tested within the system.

## Facts
- The `hermes project` CLI supports subcommands: create, list, show, add-folder, remove-folder, rename, set-primary, use, archive, restore, and bind-board.
- Projects are human-named workspaces that can span multiple folders/repos and anchor desktop session grouping.
- `hermes_cli/test_projects_cli.py` implements tests for the `hermes project` CLI dispatch via `projects_cmd`.
- `tests/tui_gateway/test_projects_rpc.py` contains multiple usages of `repo.mkdir(parents=True)`.

## Concepts
- CLI subcommand pattern
- Project management workspace
- argparse subparser dispatch
- hermes project

## Files
- `tests/hermes_cli/test_projects_db.py`
- `tests/hermes_cli/test_projects_cli.py`
- `tests/tui_gateway/test_projects_rpc.py`
- `tests/tui_gateway/test_project_tree*.py`
- `website/docs/reference/cli-commands.md`

_Importance: 4 · Confidence: 1_

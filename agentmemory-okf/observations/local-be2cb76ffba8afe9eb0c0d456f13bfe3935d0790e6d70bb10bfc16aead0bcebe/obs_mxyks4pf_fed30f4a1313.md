---
type: CommandRun
title: Inspect kanban CLI workspace/branch/worktree flag parsers
description: Read kanban.py and kanban_parser.py to clarify workspace, branch, and task creation arguments.
resource: agentmemory://observation/obs_mxyks4pf_fed30f4a1313
tags: ["kanban CLI", "argparse argument parsing", "workspace/worktree resolution", "task creation flags", "commandrun"]
timestamp: 2026-12-22T10:43:01.971186+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command inspected kanban CLI code to understand how workspace, branch, and create arguments are parsed. This clarifies the contract for task creation and workspace/worktree handling in the Hermes agent repo.

## Facts
- The state flag helper in hermes_cli/kanban.py requires --state-type and --state-name together or neither, returning an empty dict when both are omitted.
- _parse_workspace_flag accepts scratch, worktree, worktree:<path>, and dir:<path>; omitted input returns (None, None) so create_task can distinguish a default from an explicit scratch, while missing paths or unknown values raise argparse.ArgumentTypeError.
- _parse_branch_flag rejects empty names, names starting with '-', and whitespace-containing branch names.
- The kanban create parser supports --body and mutually exclusive --body-file (with '-' meaning stdin), --assignee, repeatable --parent, --workspace, --branch (example wt/t6-wire), and --project (id or slug) that anchors the task's worktree under the project's primary repo with a deterministic branch.
- The first board is 'default' and always exists; tasks on one board cannot collide with tasks on another.

## Concepts
- kanban CLI
- argparse argument parsing
- workspace/worktree resolution
- task creation flags

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_parser.py`

_Importance: 4 · Confidence: 1_

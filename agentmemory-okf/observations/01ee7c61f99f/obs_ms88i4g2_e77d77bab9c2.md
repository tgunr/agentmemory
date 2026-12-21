---
type: Search
title: Search for tree/parent/nest patterns in projects_cmd.py
description: Searched pattern "tree|parent|nest|commonpath|startswith" in projects_cmd.py
resource: agentmemory://observation/obs_ms88i4g2_e77d77bab9c2
tags: ["argparse subparsers", "CLI subcommand tree", "kanban worktree", "branch management", "search"]
timestamp: 2026-07-31T00:58:47.420587+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 4
confidence: 1
---
# Summary

A file search in projects_cmd.py revealed that the CLI uses argparse parent_subparsers to attach a project subcommand tree (lines 25-26), and kanban tasks are given deterministic worktrees and branches anchored to their project's repo (lines 5, 32, 320). This indicates the code manages kanban task worktrees within a project-based CLI structure.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/hermes_cli/projects_cmd.py for pattern "tree|parent|nest|commonpath|startswith"
- Found 6 matches across lines 5, 23, 25, 26, 32, and 320
- Line 25 shows the project subcommand tree is attached via argparse parent_subparsers
- Lines 5, 32, and 320 reference kanban task worktrees and branches anchored to project repos

## Concepts
- argparse subparsers
- CLI subcommand tree
- kanban worktree
- branch management

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_cmd.py`

_Importance: 4 · Confidence: 1_

---
type: discovery
title: Hermes CLI project and profile delete help
description: Explored ~/.hermes CLI commands for workspace projects and profile deletion
resource: agentmemory://observation/obs_muqnr2bp_a62febee6067
tags: ["Hermes CLI", "project workspaces", "profile management", "kanban board binding", "discovery"]
timestamp: 2026-10-02T07:44:54.656982+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

Ran help commands in ~/.hermes to learn how to manage Hermes projects and delete profiles. This clarifies project/workspace organization and safe profile removal options for later CLI use.

## Facts
- `hermes project` supports subcommands: create, list/ls, show, add-folder, remove-folder, rename, set-primary, use, archive, restore, bind-board.
- Projects are human-named workspaces spanning multiple folders/repos; they anchor desktop session grouping and, when bound to a kanban board, give tasks a deterministic worktree + branch convention; state is per-profile.
- `hermes profile delete` takes a required positional profile_name and optional `-y`/`--yes` to skip confirmation.

## Concepts
- Hermes CLI
- project workspaces
- profile management
- kanban board binding

_Importance: 2 · Confidence: 1_

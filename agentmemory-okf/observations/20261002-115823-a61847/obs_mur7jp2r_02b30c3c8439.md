---
type: discovery
title: Explore Hermes CLI capabilities
description: Discovered kanban and project management commands via hermes CLI
resource: agentmemory://observation/obs_mur7jp2r_02b30c3c8439
tags: ["CLI task orchestration", "Kanban swarm", "Workspace management", "SQLite-backed task board", "Atomic task claiming", "discovery"]
timestamp: 2026-10-02T16:59:03.216976+00:00
source: agentmemory
session_id: 20261002_115823_a61847
importance: 5
confidence: 1
---
# Summary

The user inspected the help menus for 'hermes kanban' and 'hermes project' to understand the CLI's task orchestration and project management capabilities. This reveals how the system handles task dependencies, worker claims, and workspace organization.

## Facts
- hermes kanban provides a SQLite-backed task board for task claiming, assignment, and swarming.
- kanban subcommands include init, boards, create, swarm, claim, and assign.
- hermes project manages workspaces that can span multiple folders/repos.
- projects can be bound to kanban boards via 'bind-board' to establish worktree/branch conventions.

## Concepts
- CLI task orchestration
- Kanban swarm
- Workspace management
- SQLite-backed task board
- Atomic task claiming

_Importance: 5 · Confidence: 1_

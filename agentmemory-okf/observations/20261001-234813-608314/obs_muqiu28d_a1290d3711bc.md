---
type: CommandRun
title: Inspect hermes kanban CLI help and reassign subcommand
description: Checked available kanban subcommands and reassign usage
resource: agentmemory://observation/obs_muqiu28d_a1290d3711bc
tags: ["Kanban task board", "SQLite-backed task management", "Task reassignment", "commandrun"]
timestamp: 2026-10-02T05:27:16.427297+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 2
confidence: 1
---
# Summary

Ran hermes kanban --help and hermes kanban reassign --help to discover available task-board operations. The output confirmed the full subcommand surface and that reassign moves a task to another profile with optional reclaim. Output was truncated by head, so detailed reassign flags may not be fully captured.

## Facts
- hermes kanban is a durable SQLite-backed task board shared across Hermes profiles
- Tasks are claimed atomically, support dependencies, and run in isolated workspaces per named profile
- reassign subcommand reassigns a task to a different profile, optionally reclaiming first
- Subcommands include init, boards, create, swarm, list, show, assign, set-model, reclaim, reassign, diagnostics, link, unlink, claim, comment, attach, complete, edit, block, schedule, unblock, request-review, request-changes, reopen-review, promote, archive, tail, dispatch, watch, stats, notify-*, log, runs, heartbeat, assignees, context, specify, decompose, gc, repair
- daemon subcommand is deprecated; dispatcher now runs in the gateway

## Concepts
- Kanban task board
- SQLite-backed task management
- Task reassignment

_Importance: 2 · Confidence: 1_

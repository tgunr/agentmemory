---
type: CommandRun
title: Hermes kanban CLI help output retrieved
description: Executed hermes binary and kanban --help to inspect available subcommands
resource: agentmemory://observation/obs_mxyk6x3e_97ffd0ef2e42
tags: ["hermes kanban", "SQLite-backed task board", "atomic task claiming", "CLI subcommands", "commandrun"]
timestamp: 2026-12-22T10:26:32.330120+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command verified the hermes executable exists and printed the kanban subcommand help. The output reveals a full-featured task board system with atomic claiming, dependencies, and profile-isolated execution, relevant for understanding how Hermes manages work items.

## Facts
- Hermes binary located at /home/davec/.hermes/hermes-agent/.hermes/bin/hermes (7745 bytes, executable, dated Dec 16 11:04)
- `hermes kanban --help` lists subcommands: init, boards, create, swarm, list/ls, show, assign, set-model, reclaim, reassign, diagnostics/diag, link, unlink, claim, comment, attach, attachments, attach-rm, complete, edit, block, schedule, unblock, request-review, request-changes, reopen-review, promote, archive, tail, dispatch, daemon, watch, stats, notify-subscribe, notify-list, notify-unsubscribe, log, runs, heartbeat, assignees, context, specify, decompose, gc, repair
- Kanban is a durable SQLite-backed task board shared across Hermes profiles
- Tasks are claimed atomically, support parent-child dependencies, and run in isolated workspaces by named profile
- Documentation: https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban

## Concepts
- hermes kanban
- SQLite-backed task board
- atomic task claiming
- CLI subcommands

## Files
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 4 · Confidence: 1_

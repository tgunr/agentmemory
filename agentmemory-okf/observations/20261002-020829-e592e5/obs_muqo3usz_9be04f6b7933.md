---
type: CommandRun
title: hermes kanban help shows subcommands; task is not valid
description: Ran hermes kanban --help and hermes kanban task --help in ~/.hermes
resource: agentmemory://observation/obs_muqo3usz_9be04f6b7933
tags: ["hermes kanban CLI subcommand discovery", "SQLite-backed task board", "atomic task claiming", "commandrun"]
timestamp: 2026-10-02T07:54:51.441872+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

The user inspected the hermes kanban CLI to discover available subcommands. The help output lists 38 subcommands for board and task management, and confirms there is no `task` subcommand, returning a did-you-mean suggestion for `stats`. This establishes the command surface for the Hermes kanban task board system.

## Facts
- hermes kanban subcommands include: init, boards, create, swarm, list/ls, show, assign, set-model, reclaim, reassign, diagnostics/diag, link, unlink, claim, comment, attach, attachments, attach-rm, complete, edit, block, schedule, unblock, request-review, request-changes, reopen-review, promote, archive, tail, dispatch, daemon, watch, stats, notify-subscribe, notify-list, notify-unsubscribe, log, runs, heartbeat, assignees, context, specify, decompose, gc, repair
- hermes kanban: 'task' is not a valid command; suggestion was 'stats'
- Board is durable SQLite-backed, shared across Hermes profiles, tasks claimed atomically, support dependencies, executed by named profile in isolated workspace
- Docs: https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban

## Concepts
- hermes kanban CLI subcommand discovery
- SQLite-backed task board
- atomic task claiming

## Files
- `~/.hermes`

_Importance: 5 · Confidence: 1_

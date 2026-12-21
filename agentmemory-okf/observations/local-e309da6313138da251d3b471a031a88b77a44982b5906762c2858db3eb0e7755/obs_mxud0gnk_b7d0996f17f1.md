---
type: CommandRun
title: hermes kanban help shows stats, not status, as valid command
description: Terminal exploration of Hermes kanban CLI subcommands
resource: agentmemory://observation/obs_mxud0gnk_b7d0996f17f1
tags: ["Hermes kanban", "SQLite-backed task board", "CLI subcommand exploration", "commandrun"]
timestamp: 2026-12-19T11:54:29.072457+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

A terminal command explored the Hermes kanban CLI help and attempted a nonexistent `status` subcommand. The help output revealed the full subcommand set, and the error suggested `stats` as the correct alternative. This confirms `status` is not part of the kanban interface and documents the available task management commands.

## Facts
- Command run: export PATH="$HOME/.hermes/bin:$PATH"; hermes kanban --help 2&1 | head -40; echo ---; hermes kanban status 2&1 | head -40
- hermes kanban --help lists subcommands: init, boards, create, swarm, list, ls, show, assign, set-model, reclaim, reassign, diagnostics, diag, link, unlink, claim, comment, attach, attachments, attach-rm, complete, edit, block, schedule, unblock, request-review, request-changes, reopen-review, promote, archive, tail, dispatch, daemon, watch, stats, notify-subscribe, notify-list, notify-unsubscribe, log, runs, heartbeat, assignees, context, specify, decompose, gc, repair
- `hermes kanban status` is invalid; suggestion: use `stats` instead
- Exit code 0, duration 9446 ms, no error
- Hermes kanban is a durable SQLite-backed task board shared across Hermes profiles; tasks claimed atomically, support dependencies, run in isolated workspaces

## Concepts
- Hermes kanban
- SQLite-backed task board
- CLI subcommand exploration

## Files
- `$HOME/.hermes/bin/hermes`

_Importance: 3 · Confidence: 1_

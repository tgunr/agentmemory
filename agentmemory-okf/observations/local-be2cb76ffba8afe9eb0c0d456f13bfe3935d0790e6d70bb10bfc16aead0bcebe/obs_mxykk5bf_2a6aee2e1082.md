---
type: CommandRun
title: hermes kanban subcommand help output
description: Inspected block, unblock, promote, and dispatch CLI help via terminal
resource: agentmemory://observation/obs_mxykk5bf_2a6aee2e1082
tags: ["CLI help inspection", "kanban task management", "hermes CLI", "commandrun"]
timestamp: 2026-12-22T10:36:49.515471+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

The agent retrieved help text for four hermes kanban subcommands to understand their arguments and options. This documents the CLI surface for task blocking, unblocking, promotion, and dispatch without making any state changes.

## Facts
- Command ran: /home/davec/.hermes/hermes-agent/.hermes/bin/hermes kanban {block,unblock,promote,dispatch} --help
- Exit code 0, status ok, duration 10929 ms
- kanban block: positional task_id and reason; options --ids (bulk), --kind {capability,dependency,needs_input,transient}
- kanban unblock: positional task_ids; option --reason
- kanban promote: positional task_id and reason; options --ids (bulk), --dry-run, --json
- kanban dispatch: options --dry-run, --max, --failure-limit (default 2), --json

## Concepts
- CLI help inspection
- kanban task management
- hermes CLI

## Files
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 3 · Confidence: 1_

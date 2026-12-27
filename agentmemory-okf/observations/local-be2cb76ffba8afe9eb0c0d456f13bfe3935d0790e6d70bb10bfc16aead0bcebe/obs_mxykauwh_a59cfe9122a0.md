---
type: CommandRun
title: Hermes kanban CLI help output for edit, reclaim, reassign
description: terminal command displaying usage for three hermes kanban subcommands
resource: agentmemory://observation/obs_mxykauwh_a59cfe9122a0
tags: ["CLI help", "hermes kanban subcommands", "task management CLI", "commandrun"]
timestamp: 2026-12-22T10:29:36.113562+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

The agent ran help commands for three hermes kanban subcommands (edit, reclaim, reassign) to discover their CLI interfaces. The output confirms edit modifies task fields and stores structured metadata, reclaim records a reason for taking back a task, and reassign changes the assigned profile with an optional reclaim flag required for running tasks.

## Facts
- Command executed: $H kanban edit --help, $H kanban reclaim --help, $H kanban reassign --help where $H=/home/davec/.hermes/hermes-agent/.hermes/bin/hermes
- hermes kanban edit takes task_id positional and options: --title, --body, --priority, --result, --summary, --metadata
- hermes kanban reclaim takes task_id positional and option: --reason
- hermes kanban reassign takes task_id and profile positional, options: --reclaim (required if task is running) and --reason
- --summary on edit falls back to --result if omitted; --metadata stores a JSON dict on the latest completed run
- All three commands exited with code 0 and no errors

## Concepts
- CLI help
- hermes kanban subcommands
- task management CLI

## Files
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 3 · Confidence: 1_

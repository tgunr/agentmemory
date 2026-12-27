---
type: CommandRun
title: Hermes kanban edit CLI help retrieved
description: Ran hermes kanban edit --help to view available options
resource: agentmemory://observation/obs_muqi1al0_4b556f7bea47
tags: ["CLI help documentation", "kanban task editing", "hermes CLI", "commandrun"]
timestamp: 2026-10-02T05:04:54.225824+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 3
confidence: 1
---
# Summary

The user invoked hermes kanban edit --help to inspect the CLI interface for editing kanban tasks. The command succeeded and returned the full usage syntax plus descriptions of all available flags for modifying task attributes and backfilling result text.

## Facts
- Command executed: hermes kanban edit --help
- Exit code: 0, no error
- Positional argument: task_id
- Options: --title, --body, --priority, --result, --summary, --metadata
- --summary falls back to --result if omitted
- --metadata accepts a JSON dict of structured facts to store on the latest completed run

## Concepts
- CLI help documentation
- kanban task editing
- hermes CLI

## Files
- `/Users/davec`

_Importance: 3 · Confidence: 1_

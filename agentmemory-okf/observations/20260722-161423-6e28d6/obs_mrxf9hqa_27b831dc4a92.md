---
type: FileRead
title: Slash command dispatch section in cli.py
description: Lines 8540-8615 of Hermes agent CLI command router
resource: agentmemory://observation/obs_mrxf9hqa_27b831dc4a92
tags: ["slash command dispatch", "REPL command router", "destructive command confirmation", "fileread"]
timestamp: 2026-07-23T11:22:34.110065+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 4
confidence: 1
---
# Summary

Read a section of the Hermes CLI command dispatcher showing the if-elif chain that routes canonical slash commands to their handler methods. The excerpt reveals confirmation flows for destructive commands (new, undo), optional argument parsing for /undo, and retry message re-queuing mechanics. This is core REPL command routing logic.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/cli.py, offset 8540, limit 80 lines
- Command handlers observed: new, resume, sessions, model, codex-runtime, personality, pet, hatch, retry, prompt, undo, branch, save, cron, suggestions, blueprint, curator, kanban, skills, learn, memory, platforms
- The "/new" command triggers confirmation then calls self.new_session(title=title)
- The "/undo" command parses an optional integer turn count (default 1), validates it, shows a confirmation message, then calls self.undo_last(_undo_n)
- Cancelled confirmations return True to keep the REPL alive
- The "/retry" command calls self.retry_last() and re-queues the message via self._pending_input

## Concepts
- slash command dispatch
- REPL command router
- destructive command confirmation

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_

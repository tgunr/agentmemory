---
type: FileRead
title: Read cli.py command dispatch section
description: Hermes CLI agent file at /Users/davec/.hermes/hermes-agent/cli.py, lines 12250-12309
resource: agentmemory://observation/obs_mtc062a9_7dc31b1fade8
tags: ["CLI slash command dispatch", "hermes-cli command handler pattern", "dynamic command import", "fileread"]
timestamp: 2026-08-27T20:56:14.829631+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

Read a section of the large Hermes CLI agent file cli.py showing the slash command dispatch logic. The elif chain maps canonical command names to handler methods, with egress using a dynamic import from hermes_cli.slash_exec. This reveals the command routing architecture of the CLI.

## Facts
- File cli.py has 21692 total lines and 1011498 bytes; read was truncated at offset 12250-12309
- Content shows a long elif chain dispatching slash commands: save, cron, suggestions, blueprint, curator, kanban, skills, learn, init, memory, platforms, status, context, egress, statusbar, diff, battery, timestamps, verbose, focus, footer, yolo, approvals, reasoning, fast, compress
- egress command dynamically imports CommandContext and execute_command from hermes_cli.slash_exec and executes with surface="cli"
- statusbar command toggles self._status_bar_visible; yolo calls self._toggle_yolo(); verbose calls self._toggle_verbose()

## Concepts
- CLI slash command dispatch
- hermes-cli command handler pattern
- dynamic command import

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: CommandDef registrations found in Hermes CLI commands.py
description: Searched for CommandDef( pattern in commands.py, returned 40 matches
resource: agentmemory://observation/obs_mt4i5igo_07d03a7981c9
tags: ["CLI command registration", "CommandDef pattern", "Hermes CLI", "commandrun"]
timestamp: 2026-08-22T14:57:32.853068+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A search_files command was executed to find all CommandDef registrations in the Hermes CLI commands.py file. The search returned 40 matches showing CLI command definitions organized by line number, spanning Session and Configuration categories. This reveals the command registry structure for the Hermes CLI tool.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/hermes_cli/commands.py
- Pattern searched: CommandDef(
- Total count: 40 matches
- Match format: path-grouped with indented line number and content
- Commands span categories: Session and Configuration
- First command: "start" at line 144
- Configuration commands include "export" (line 179) and "import" (line 181)
- Session commands include: new, topic, clear, redraw, history, save, retry, prompt, undo, title, handoff, branch, worktree, compress, rollback, snapshot, stop, pause, approve, deny, background, agents, journey, queue, steer, goal, heartbeat, refine, loop, moa, subgoal, status, egress

## Concepts
- CLI command registration
- CommandDef pattern
- Hermes CLI

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 5 · Confidence: 1_

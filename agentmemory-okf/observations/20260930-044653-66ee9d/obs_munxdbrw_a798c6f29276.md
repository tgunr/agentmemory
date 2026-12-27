---
type: CommandRun
title: Read Hermes CLI command registry lines 50-95
description: executed via hermes_tools.read_file on commands.py
resource: agentmemory://observation/obs_munxdbrw_a798c6f29276
tags: ["command registry", "CLI commands", "Hermes CLI", "CommandDef", "commandrun"]
timestamp: 2026-09-30T09:50:51.353568+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

A code execution read lines 50-95 of the Hermes CLI commands registry, exposing the COMMAND_REGISTRY list with Session and Configuration command definitions and their metadata such as aliases, busy policies, and CLI-only restrictions. This reveals the command architecture used by the Hermes agent CLI.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/hermes_cli/commands.py, offset=50, limit=80
- COMMAND_REGISTRY is a list[CommandDef] containing session and configuration commands
- Session commands include: start, new, topic, clear, redraw, history, save, retry, prompt, undo, title, handoff, branch, worktree, compress, rollback, snapshot, stop, pause
- Configuration commands include: export, import
- CommandDef properties observed: aliases, args_hint, gateway_only, cli_only, desktop, busy_policy, busy_handler, argument_mode, subcommands
- Output truncated at line 95 (pause command definition)

## Concepts
- command registry
- CLI commands
- Hermes CLI
- CommandDef

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 4 · Confidence: 1_

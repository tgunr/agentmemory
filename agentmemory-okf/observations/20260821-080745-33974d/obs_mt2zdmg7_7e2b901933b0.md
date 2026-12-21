---
type: FileRead
title: EXECUTORS dict in slash_exec.py
description: Command executor mapping and dispatch functions
resource: agentmemory://observation/obs_mt2zdmg7_7e2b901933b0
tags: ["command executor pattern", "command dispatch", "Callable type hint", "hermes_cli", "fileread"]
timestamp: 2026-08-21T13:24:12.388026+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

A terminal command displayed lines 249-285 of slash_exec.py, revealing the EXECUTORS dictionary and three dispatch functions. The dict maps six migrated commands to their executors, while resolve_executor, run_execute, and execute_command provide lookup and invocation with graceful handling of unmigrated commands by returning None or raising LookupError.

## Facts
- EXECUTORS: dict[str, Callable[[CommandContext], CommandReply]] maps six command names to executor functions
- Keys are version, egress, profile, bundles, gateway_help, gateway_commands backed by _exec_version, _exec_egress, _exec_profile, _exec_bundles, _exec_help, _exec_commands
- resolve_executor(cmd_def) returns the shared executor via cmd_def.execute attribute, or None when not migrated
- run_execute(cmd_def, ctx) invokes the registry-owned executor if available, else returns None
- execute_command(name, ctx) resolves command by name via hermes_cli.commands.resolve_command and raises LookupError when unknown or not migrated
- Source file: ~/.hermes/hermes-agent/hermes_cli/slash_exec.py, lines 249-285

## Concepts
- command executor pattern
- command dispatch
- Callable type hint
- hermes_cli

## Files
- `~/.hermes/hermes-agent/hermes_cli/slash_exec.py`

_Importance: 4 · Confidence: 1_

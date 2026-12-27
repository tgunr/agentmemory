---
type: Search
title: Dynamic command dispatch lookup in cli_commands_mixin.py
description: Searched for non-definition _handle_*_command calls
resource: agentmemory://observation/obs_munxgaem_ab6573584480
tags: ["dynamic dispatch", "command handler mixin", "search"]
timestamp: 2026-09-30T09:53:09.548136+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

A grep for explicit _handle_*_command invocations (excluding definitions) in cli_commands_mixin.py returned a single hit at line 1377, indicating most command handlers are dispatched dynamically rather than called directly.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py
- Only one non-definition call found: line 1377 invokes self._handle_resume_command(f"/resume {arg}")
- Other command handlers are likely invoked via dynamic dispatch using getattr(self, f"_handle_{cmd}_command")

## Concepts
- dynamic dispatch
- command handler mixin

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`

_Importance: 3 · Confidence: 1_

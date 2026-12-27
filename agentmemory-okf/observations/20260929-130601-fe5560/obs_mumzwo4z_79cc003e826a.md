---
type: CommandRun
title: Grep search for command.dispatch and exec references
description: Searched TUI gateway contracts and desktop lib for dispatch/exec patterns
resource: agentmemory://observation/obs_mumzwo4z_79cc003e826a
tags: ["command dispatch", "grep code search", "TypeScript RPC contracts", "commandrun"]
timestamp: 2026-09-29T18:14:06.896696+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Ran three grep commands via subprocess to locate command.dispatch definitions and exec references across the Hermes agent codebase. Found command.dispatch in the TUI gateway contracts tools_commands.py and numerous files under desktop/src/lib/ containing exec. The registry JSON grep was empty. This appears to be an investigative search to understand dispatch and execution command patterns.

## Facts
- command.dispatch method defined at tui_gateway/contracts/tools_commands.py:278 with CommandDispatchParams and CommandDispatchResult
- Line 290 in tools_commands.py documents command.dispatch directive fields with type set
- Binary pyc file __pycache__/tools_commands.cpython-314.pyc also matched command.dispatch
- grep of desktop-slash-registry.json for exec returned no matches
- 18 files under apps/desktop/src/lib/ contain the string "exec"
- SyntaxWarnings raised for invalid escape sequences "\\." and "\\|" in grep patterns

## Concepts
- command dispatch
- grep code search
- TypeScript RPC contracts

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/tools_commands.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-registry.json`

_Importance: 5 · Confidence: 1_

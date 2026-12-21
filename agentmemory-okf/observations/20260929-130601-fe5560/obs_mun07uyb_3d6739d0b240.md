---
type: FileRead
title: Read tui_gateway/methods_tools.py lines 500-559
description: Hermes agent TUI gateway command methods
resource: agentmemory://observation/obs_mun07uyb_3d6739d0b240
tags: ["command discovery", "subprocess execution", "JSON-RPC methods", "environment variable inheritance", "quick command dispatch", "fileread"]
timestamp: 2026-09-29T18:22:48.943497+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read a section of the Hermes TUI gateway methods file covering command discovery, CLI execution, command resolution, and quick command dispatch. The code shows defensive error handling for skill/plugin discovery, subprocess execution with credential inheritance, and environment management for ambient PYTHONPATH preservation.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py (1836 lines, 94913 bytes)
- Lines 500-518 show skill/command discovery with try/except error handling and warning accumulation
- @method("cli.exec") at line 522 runs `python -m hermes_cli.main` with argv, non-interactive only, timeout capped at 600s, output truncated at 48000 chars
- cli.exec uses _compat.restore_ambient_pythonpath() and hermes_subprocess_env(inherit_credentials=True) for environment
- @_rpc("command.resolve", 5012) at line 541 resolves command names returning canonical name, description, category
- _dispatch_quick at line 553 is a command dispatch stage that loads quick_commands config and builds sanitized subprocess env
- Read was truncated; hint suggests offset=560 to continue

## Concepts
- command discovery
- subprocess execution
- JSON-RPC methods
- environment variable inheritance
- quick command dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

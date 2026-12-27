---
type: FileRead
title: Read TUI gateway methods_tools.py command dispatch section
description: Lines 440-519 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mu72sbhr_d4c04835550a
tags: ["command dispatch", "subprocess credential inheritance", "output redaction", "plugin command handler", "fileread"]
timestamp: 2026-09-18T14:50:23.916841+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Read lines 440-519 of methods_tools.py revealing the TUI gateway's command catalog, CLI execution, command resolution, quick command dispatch, and plugin command handling. The code shows credential inheritance patterns for subprocess execution, output redaction, and size caps on command output. A _session_home_scope context manager begins at the end of the truncated read.

## Facts
- Catalog discovery aggregates quick commands, plugin commands, and skills with warning fallbacks per discovery block
- cli.exec method runs python -m hermes_cli.main with argv, output capped at 48000 chars, timeout clamped to max 600s
- command.resolve RPC maps command names to canonical name, description, and category, returns error 4011 for unknown commands
- _dispatch_quick handles quick commands of type "exec" via subprocess.run with shell=True and type "alias" via target mapping
- Quick command subprocess env uses build_subprocess_env(); cli.exec uses hermes_subprocess_env(inherit_credentials=True)
- Quick command output is redacted via agent.redact.redact_sensitive_text and capped at 4000 chars
- Plugin commands resolved through hermes_cli.plugins.get_plugin_command_handler and resolve_plugin_command_result
- _session_home_scope context manager begins at line 518 (truncated)

## Concepts
- command dispatch
- subprocess credential inheritance
- output redaction
- plugin command handler

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

---
type: FileRead
title: command.dispatch handler: quick commands, plugins, and skill bundles
description: Read of tui_gateway/methods_tools.py lines 445+ showing the command dispatch method
resource: agentmemory://observation/obs_mt38ssof_c66eb3dc6805
tags: ["command dispatch", "quick commands", "subprocess execution", "credential sanitization / build_subprocess_env", "plugin command handler", "skill bundle invocation", "fileread"]
timestamp: 2026-08-21T17:47:56.843490+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 6
confidence: 1
---
# Summary

The file read exposed the command.dispatch method that handles slash-commands in the TUI gateway. It supports quick commands (exec with sanitized subprocess environment to avoid leaking API keys, and alias), then falls back to plugin handlers and skill bundles, with output redaction and a 4018 error code for failures. This matters because it shows the security boundary where arbitrary commands execute in the TUI server process.

## Facts
- Handler registered with @method("command.dispatch") at line 445 in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Resolves command name via _resolve_name, retrieves session from _sessions by session_id
- Loads quick commands from config; "exec" type runs via subprocess.run with shell=True, 30s timeout, stdin=DEVNULL, UTF-8 with errors="replace", and windows_hide_flags on Windows
- Exec quick commands use sanitized_env from build_subprocess_env() in tools.environments.local to prevent credential leakage from os.environ
- Command output is capped at 4000 chars and passed through agent.redact.redact_sensitive_text; failures return error code 4018
- Fallback chain: plugin command handler via hermes_cli.plugins, then skill bundle invocation via agent.skill_bundles when hermes_cli.commands.resolve_command returns None
- "alias" quick command type returns the target directly without execution

## Concepts
- command dispatch
- quick commands
- subprocess execution
- credential sanitization / build_subprocess_env
- plugin command handler
- skill bundle invocation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_

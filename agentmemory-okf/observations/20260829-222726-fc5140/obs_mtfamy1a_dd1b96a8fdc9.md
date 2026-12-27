---
type: FileRead
title: Read command.dispatch handler in methods_tools.py (lines 490-559)
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mtfamy1a_dd1b96a8fdc9
tags: ["quick command execution", "environment sanitization", "subprocess security", "command dispatch handler", "credential leakage prevention", "fileread"]
timestamp: 2026-08-30T04:12:37.193996+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

Read the command.dispatch method handler which implements quick command execution (exec and alias types) with security measures including env sanitization, output redaction, subprocess sandboxing, and Windows-specific flags. The handler also falls back to plugin command handlers for unmatched names. This matters because it shows how the TUI gateway safely executes user-configured commands while preventing credential leakage.

## Facts
- Handler for "command.dispatch" method resolves command names via _resolve_name and looks up quick commands from _load_cfg().get("quick_commands", {})
- Exec-type quick commands run via subprocess.run with shell=True, 30s timeout, stdin=DEVNULL, utf-8 encoding with errors="replace" (#53137), and windows_hide_flags() on Windows
- Environment is sanitized via build_subprocess_env() from tools.environments.local to prevent API key leakage since quick commands run in the TUI server process
- _substitute_quick_command_args is imported absolutely from tui_gateway.methods_tools because the handler is rebound onto server.py globals at install time (method_ctx), so the module-local name is not in scope
- Command output is capped at 4000 chars and passed through agent.redact.redact_sensitive_text before returning
- Non-zero exit codes return error 4018; success returns {type: "exec", output}
- Alias-type quick commands return {type: "alias", target}; unmatched commands fall through to hermes_cli.plugins plugin command handlers
- File is 2643 lines total, 102851 bytes; this read showed lines 490-559 (truncated, continue at offset 560)

## Concepts
- quick command execution
- environment sanitization
- subprocess security
- command dispatch handler
- credential leakage prevention

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_

---
type: file_edit
title: Add argument substitution to quick exec commands
description: Patch in TUI gateway tool execution to pass user args into shell commands
resource: agentmemory://observation/obs_mto686uq_d6a75ca1830c
tags: ["quick command arguments", "placeholder substitution", "subprocess execution", "sanitized environment", "TUI gateway tooling", "file_edit"]
timestamp: 2026-09-05T09:19:05.902898+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A patch was applied to the TUI gateway tool runner so quick exec commands can receive and expand argument placeholders instead of ignoring the supplied argument. This fixes the prompt/argument path so scripts receive the intended input while preserving the sanitized environment and output redaction behavior.

## Facts
- Edited /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py in the quick exec branch.
- Changed execution to assign cmd = qc.get("command", "") instead of passing qc.get directly to subprocess.run.
- When arg is truthy, the patch calls _substitute_quick_command_args(cmd, arg) to expand $1 and $@ placeholders before execution.
- The subprocess still runs with shell=True, a sanitized environment from tools.environments.local.build_subprocess_env, and _capture_run_kwargs(30).
- Existing output handling remains: output is joined and capped at 4000 characters, then redacted with agent.redact.redact_sensitive_text when non-empty, and nonzero return codes are still handled.
- Patch reported success with lint status ok.
- Tool warned the file was last read with offset/limit pagination as a partial view and should be re-read before overwriting.

## Concepts
- quick command arguments
- placeholder substitution
- subprocess execution
- sanitized environment
- TUI gateway tooling

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

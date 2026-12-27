---
type: FileRead
title: Read TUI gateway quick command handling
description: Read methods_tools.py lines 516-555 for quick command, alias, and plugin dispatch context
resource: agentmemory://observation/obs_mtfaxcq9_c6e64d52fe27
tags: ["TUI gateway", "quick command execution", "subprocess", "UTF-8 lossy decoding", "Windows subprocess creation flags", "output redaction", "plugin command dispatch", "fileread"]
timestamp: 2026-08-30T04:20:42.788579+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 2
confidence: 1
---
# Summary

The read inspected a slice of methods_tools.py that handles quick commands and aliases in the TUI gateway. It shows subprocess execution with forced UTF-8 lossy decoding, a 30-second timeout, hidden Windows flags, combined output truncation, sensitive-output redaction, and error 4018 on failure. The same region begins plugin command handler lookup, indicating quick or alias commands are resolved before plugin dispatch.

## Facts
- Read /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py with offset 516 and limit 40; output covered lines 516-555 of 2643 total lines, file size 102851 bytes, and reported truncated.
- Quick command execution calls _substitute_quick_command_args with qc command and arg through subprocess.run using shell=True, capture_output=True, and text=True.
- Subprocess options include encoding="utf-8", errors="replace", timeout=30, stdin=subprocess.DEVNULL, env=sanitized_env, and creationflags=windows_hide_flags(); a comment explains this forces UTF-8 lossy decoding to prevent non-UTF-8 child output from crashing the gateway thread on locale-mismatched Windows, issue #53137.
- Output combines stdout and stderr with a newline between them when both are present, strips the result, truncates it to 4000 characters, and if non-empty imports redact_sensitive_text from agent.redact to redact sensitive text.
- A nonzero return code returns _err with code 4018 and either the output or a quick command failed message including the exit code; success returns _ok with type exec and the output.
- An alias command returns _ok with type alias and target from qc; afterward the code imports get_plugin_command_handler and resolve_plugin_command_result from hermes_cli.plugins and looks up a handler by command name.

## Concepts
- TUI gateway
- quick command execution
- subprocess
- UTF-8 lossy decoding
- Windows subprocess creation flags
- output redaction
- plugin command dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_

---
type: FileRead
title: Read quick command and plugin command dispatch logic
description: methods_tools.py lines 553-592 of 1836
resource: agentmemory://observation/obs_mumztpxg_f8be3bf52251
tags: ["quick command dispatch (exec/alias)", "subprocess execution with sanitized environment", "sensitive text redaction", "plugin slash-command handler session context binding", "tui_gateway RPC command routing", "fileread"]
timestamp: 2026-09-29T18:11:49.249724+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read a slice of methods_tools.py showing the quick command dispatcher (_dispatch_quick) which executes or aliases configured quick commands with sanitized env and redaction, and the plugin command runner (_run_plugin_command) which ensures HERMES_SESSION_* context is bound for plugin slash-command handlers on worker threads. This reveals how the TUI gateway routes user commands and manages session-scoped environment for plugins.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Total lines: 1836, file size: 94913 bytes, read was truncated at line 592
- _dispatch_quick(rid, params, session, name, arg) loads quick command config and handles type "exec" by building a sanitized subprocess env, running shell=True with 30s capture, truncating output to 4000 chars, redacting sensitive text, and returning error 4018 on non-zero exit
- _dispatch_quick handles type "alias" by returning the alias target; returns None for unknown types
- _run_plugin_command(handler, arg, session) binds session context via _set_session_context/_clear_session_context around plugin handler execution, addressing a session env binding gap on socket/worker threads (references messaging gateway issue #108698)

## Concepts
- quick command dispatch (exec/alias)
- subprocess execution with sanitized environment
- sensitive text redaction
- plugin slash-command handler session context binding
- tui_gateway RPC command routing

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

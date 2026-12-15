---
type: FileRead
title: Read command dispatch methods
description: Exploring tui_gateway/methods_tools.py for command handling logic
resource: agentmemory://observation/obs_mvf2esh7_ce1cac2175f3
tags: ["command dispatch", "JSON-RPC", "session context management", "subprocess execution", "environment sanitization", "context manager", "fileread"]
timestamp: 2026-10-19T09:41:44.488983+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 6
confidence: 1
---
# Summary

The user is inspecting the command dispatch mechanism within the TUI gateway. This reveals how quick commands, plugin commands, and session contexts (environment variables and CWD) are managed and isolated during RPC execution.

## Facts
- _dispatch_quick handles "quick_commands" of type "exec" (via subprocess) or "alias".
- _dispatch_quick uses a sanitized environment built from tools.environments.local.
- _run_plugin_command manages session context (HERMES_SESSION_*) using _set_session_context and _clear_session_context.
- _session_home_scope is a context manager that binds HERMES_HOME and cwd to the session.
- Plugin handlers and quick-commands are home-keyed or cwd-keyed depending on the scope.

## Concepts
- command dispatch
- JSON-RPC
- session context management
- subprocess execution
- environment sanitization
- context manager

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_

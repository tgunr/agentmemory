---
type: FileRead
title: slash.exec RPC method implementation in methods_tools.py
description: Lines 940-1007 of ~/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mufmuvhx_3ea1aea09c71
tags: ["slash command execution", "RPC method handler", "SlashWorker lazy initialization", "thread-safe double-checked locking", "fileread"]
timestamp: 2026-09-24T14:34:24.879752+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

Read the slash.exec RPC method which handles slash command execution in the TUI gateway. It implements routing logic that directs pending-input commands, bundles, skills, and plugins to command.dispatch or plugin handlers, while regular slash commands run through a lazily-initialized SlashWorker with thread-safe spawning to prevent duplicate worker forks.

## Facts
- slash.exec handler defined at line 945 with @method("slash.exec") decorator
- Command string is stripped of leading "/" and split into base command and argument
- Skill/bundle commands and _PENDING_INPUT_COMMANDS bypass the slash worker and route to command.dispatch
- Plugin commands bypass the worker but return normal slash.exec output via _run_plugin_command
- _WORKER_BLOCKED_COMMANDS with snapshot restore argument returns error 4018, directing to command.dispatch
- slash_worker is lazily spawned with double-checked locking using session.setdefault("_slash_spawn_lock", threading.Lock())
- _SlashWorker initialized with session_key, model, and profile_home; attached via _attach_worker
- Session control slashes trigger _publish_session_control_snapshot after worker.run completes
- Worker errors return error 5030; worker.close() is called and slash_worker set to None on failure

## Concepts
- slash command execution
- RPC method handler
- SlashWorker lazy initialization
- thread-safe double-checked locking

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

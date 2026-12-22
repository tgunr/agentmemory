---
type: CommandRun
title: Slash exec worker spawning with per-session lock
description: Extracted slash.exec method from tui_gateway/methods_tools.py lines 120-260
resource: agentmemory://observation/obs_mt4ieu1p_af70572e074e
tags: ["thread safety", "per-session locking", "worker race condition", "MCP-fleet worker", "slash command execution", "commandrun"]
timestamp: 2026-08-22T15:04:47.770607+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A terminal command extracted the slash.exec implementation from tui_gateway/methods_tools.py. The code shows a concurrency guard: a per-session lock prevents multiple concurrent slash commands from each spawning a full MCP-fleet worker, which would leak unclosed workers on the losing side of a race. On failure the worker is closed, the session reference cleared, and error 5030 is returned.

## Facts
- Code runs in ~/.hermes/hermes-agent/tui_gateway/methods_tools.py within @method("slash.exec")
- Per-session spawn lock (_slash_spawn_lock) serializes first-use _SlashWorker creation under _sessions_lock
- _attach_worker registers the worker for the session_id
- worker.run(cmd) executes the command; _mirror_slash_side_effects runs afterward
- On exception, worker.close() is called, slash_worker set to None, error 5030 returned
- Comment warns concurrent slash commands on same session could each fork an MCP-fleet worker and the race loser would leak unclosed workers

## Concepts
- thread safety
- per-session locking
- worker race condition
- MCP-fleet worker
- slash command execution

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

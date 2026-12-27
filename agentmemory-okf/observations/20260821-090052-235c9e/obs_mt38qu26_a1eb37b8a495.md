---
type: FileRead
title: Read slash command worker spawn and method handlers in methods_tools.py
description: Lines 1248-1340 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt38qu26_a1eb37b8a495
tags: ["Python threading double-checked locking", "Slash command worker spawn", "RPC method registry (@method decorator)", "MCP-fleet worker", "fileread"]
timestamp: 2026-08-21T17:46:25.321401+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read a section of methods_tools.py showing how slash commands lazily spawn a per-session _SlashWorker with thread-safe double-checked locking to prevent duplicate MCP-fleet workers, plus the insights.get and rollback.list RPC handlers. This reveals the concurrency pattern for worker initialization and the structure of registered @method handlers.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Slash command execution uses on-demand spawn as the only spawn path for fresh sessions; eager pre-warm was removed
- Double-checked locking serializes first-use _SlashWorker spawn per session using _sessions_lock and a per-session _slash_spawn_lock (threading.Lock)
- _SlashWorker is constructed with session_key, model from session agent or _resolve_model(), and profile_home; then _attach_worker is called
- Worker.run(cmd) executes the command; _mirror_slash_side_effects may add a warning to the payload
- On worker.run exception, worker.close() is called and session["slash_worker"] is set to None; returns _err(rid, 5030, str(e))
- insights.get method (line 1293) queries db.list_sessions_rich within a days cutoff and returns session/message counts
- rollback.list method (line 1318) lists checkpoints via mgr.list_checkpoints(cwd) when enabled

## Concepts
- Python threading double-checked locking
- Slash command worker spawn
- RPC method registry (@method decorator)
- MCP-fleet worker

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_

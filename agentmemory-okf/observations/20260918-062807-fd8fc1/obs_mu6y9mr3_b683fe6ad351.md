---
type: FileRead
title: Read methods_tools.py slash worker and insights handlers
description: Partial read of TUI gateway RPC methods, lines 885-929 of 1494
resource: agentmemory://observation/obs_mu6y9mr3_b683fe6ad351
tags: ["slash commands", "RPC handlers", "threading.Lock", "worker lifecycle", "MCP-fleet worker", "profile-scoped database", "insights", "fileread"]
timestamp: 2026-09-18T12:43:53.579204+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 3
confidence: 1
---
# Summary

The read covered the tail of a TUI gateway RPC handler file, focusing on slash command worker lifecycle and the start of insights handling. It documents a concurrency fix that serializes first-time slash worker spawning and profile-scoped database access.

## Facts
- Read /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py from line 885 to 929 with limit 45; output truncated and total_lines is 1494, file_size 76054; next offset is 930.
- Slash command dispatch handles plugin commands first via _plugin_command_handler(base) when base exists, then _run_plugin_command(plugin_handler, arg), returning output or Plugin command error.
- If no session slash_worker exists, concurrent slash.exec calls on the RPC pool could both see None and fork separate MCP-fleet workers, leaking one; first-use spawn is serialized under _sessions_lock with session.setdefault("_slash_spawn_lock", threading.Lock()).
- The worker is created as _SlashWorker(session["session_key"], model from session.get("agent") or _resolve_model(), profile_home=session.get("profile_home")) and attached with _attach_worker(sid, session, worker); spawn failure returns RPC error 5030 with "slash worker start failed".
- Successful slash execution returns worker.run(cmd) output or "(no output)", optionally adds warning from _mirror_slash_side_effects(sid, session, cmd), and publishes a session control snapshot when base is in _SESSION_CONTROL_SLASHES.
- Exceptions close the worker, set session["slash_worker"] to None, and return RPC error 5030 with the exception message.
- The next section registers insights.get with @_scoped_rpc("insights.get", 5017); days defaults to 30 and profile selects that profile's store, with the launch handle explicitly not used as fallback for a scoped call to avoid pinning a process-wide handle (issue #102526).
- insights.get opens _profile_db(params), returns _db_unavailable_error(rid, code=5017) when db is None, and computes cutoff as time.time() - days * 86400.

## Concepts
- slash commands
- RPC handlers
- threading.Lock
- worker lifecycle
- MCP-fleet worker
- profile-scoped database
- insights

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_

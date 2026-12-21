---
type: FileRead
title: Read TUI gateway profile session DB code
description: Inspected tui_gateway/server.py lines 340-430 for profile session store ownership and transfer guards
resource: agentmemory://observation/obs_mvxvamkb_3aca4ec1bfc0
tags: ["TUI gateway", "SessionDB ownership", "profile database isolation", "read-only session store", "hermes_state_registry", "fail-closed profile store initialization", "fileread"]
timestamp: 2026-11-01T13:30:10.230424+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 8
confidence: 1
---
# Summary

The observation shows TUI gateway logic for ownership and access to profile session databases. It emphasizes preventing cross-profile or launch-database bleed and supports read-only access for foreign profiles while allowing controlled writes for the owning profile.

## Facts
- The code refuses to transfer a shared launch SessionDB to a session agent when db is _get_db(), logs a warning, and returns False; otherwise it sets agent._owns_session_db = True and returns True.
- _open_profile_session_db opens a dedicated handle on profile_home/state.db via hermes_state_registry.acquire and raises RuntimeError if unavailable, with no silent fallback to the launch state.db.
- _bootstrap_served_profile_store seeds a served profile store when state.db is missing or empty by acquiring and then releasing/closing it, so a first read RPC can work instead of returning storage_unavailable.
- _profile_db is a context manager that yields the SessionDB for params['profile'] or None; it closes dedicated profile handles and leaves the launch-profile shared handle open.
- Foreign profile handles are read-only unless writer=True; writer mode acquires profile_home/state.db through hermes_state_registry, while non-writer mode bootstraps the store then opens it read-only with _open_session_db_at_path from hermes_cli.web_server_sessions.
- If profile session store acquisition fails, _profile_db logs a warning, sets db and owns to None/False, and yields None rather than failing.
- _canonical_profile_request canonicalizes profile basenames from older session-info payloads; Path(default_home).name was historically sent as a profile id but only wins if a real named profile exists, with hermes listed as a legal id, and unknown names fail closed in _profile_home.
- The tool output was truncated after the _canonical_profile_request docstring, so its function body was not observed.

## Concepts
- TUI gateway
- SessionDB ownership
- profile database isolation
- read-only session store
- hermes_state_registry
- fail-closed profile store initialization

## Files
- `~/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 8 · Confidence: 1_

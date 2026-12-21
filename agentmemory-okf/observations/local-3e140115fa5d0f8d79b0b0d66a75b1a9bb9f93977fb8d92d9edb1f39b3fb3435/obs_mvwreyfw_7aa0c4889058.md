---
type: FileRead
title: Read profiles.py router and profile DB helpers
description: Inspected ~/.hermes/hermes-agent/hermes_cli/web_routers/profiles.py via terminal sed/grep
resource: agentmemory://observation/obs_mvwreyfw_7aa0c4889058
tags: ["FastAPI router registration order", "late-binding dependency seam", "read-only profile state.db access", "sidebar session slice failed-load handling", "fileread"]
timestamp: 2026-10-31T18:53:47.608999+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

Executed terminal commands to view the top 60 lines of profiles.py and locate _read_profile_db / _profile_state_db definitions. The file defines FastAPI profile dashboard routes with careful router ordering and a late-binding dependency seam for test monkeypatching. The DB helper reads each profile's state.db read-only on sidebar refreshes, returning None on failure and recording errors for the caller.

## Facts
- File path: ~/.hermes/hermes-agent/hermes_cli/web_routers/profiles.py
- Two routers exist: sessions_router (/api/profiles/sessions*, projects/tree, pull-requests) and router (generic /api/profiles/{name}); registration order preserved because sessions_router was registered before the param route
- Shared helpers use late-binding seam from hermes_cli.web_deps.late so monkeypatch.setattr on owning module keeps working
- _read_profile_db(name, home, errors, fn) opens profile's read-only state.db via _open_session_db_at_path(read_only=True); returns None if missing/open fails/fn raises; warned once per (profile, message) per process
- _profile_state_db(home) returns Path(home) / "state.db"
- _profile_read_warned: set = set() tracks once-per-process warnings
- Read-only on healthy path since it runs on every sidebar refresh; must not DDL/write-lock another profile's live DB
- Imports include coalesced_read from hermes_cli.web_read_coalescing, _open_session_db_at_path from hermes_cli.web_server_sessions, and profile helpers from hermes_cli.web_server_profiles

## Concepts
- FastAPI router registration order
- late-binding dependency seam
- read-only profile state.db access
- sidebar session slice failed-load handling

## Files
- `~/.hermes/hermes-agent/hermes_cli/web_routers/profiles.py`

_Importance: 4 · Confidence: 1_

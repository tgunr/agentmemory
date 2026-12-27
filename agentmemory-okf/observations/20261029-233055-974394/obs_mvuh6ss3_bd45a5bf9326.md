---
type: FileRead
title: Profile session DB helpers in tui_gateway/server.py
description: Read of lines 480-650 covering _open_profile_session_db, _bootstrap_served_profile_store, _profile_db, _canonical_profile_request
resource: agentmemory://observation/obs_mvuh6ss3_bd45a5bf9326
tags: ["profile session store", "fail-closed DB access", "dedicated vs shared handles", "fileread"]
timestamp: 2026-10-30T04:31:58.512532+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

Inspected profile session database management helpers in the TUI gateway server. These functions handle dedicated vs shared DB handles, fail-closed profile store access, bootstrapping empty stores for served profiles, and canonicalizing legacy profile names.

## Facts
- _open_profile_session_db(profile_home) opens a dedicated handle via hermes_state_registry.acquire on profile_home/state.db, failing closed with RuntimeError on error
- _bootstrap_served_profile_store(db_path) seeds an empty/missing state.db by acquiring then releasing/closing, so read-only RPCs don't hit storage_unavailable
- _profile_db context manager yields SessionDB for params['profile']; launch profile uses shared _get_db() (not closed), foreign profiles open dedicated read-only or writer handle that is closed on exit
- Foreign-profile handles are read-only unless writer=True to avoid taking the write lock per RPC
- _canonical_profile_request(name) maps legacy basenames like ".hermes"/"hermes" to "default" unless a real named profile dir exists under profiles root

## Concepts
- profile session store
- fail-closed DB access
- dedicated vs shared handles

## Files
- `tui_gateway/server.py`

_Importance: 4 · Confidence: 1_

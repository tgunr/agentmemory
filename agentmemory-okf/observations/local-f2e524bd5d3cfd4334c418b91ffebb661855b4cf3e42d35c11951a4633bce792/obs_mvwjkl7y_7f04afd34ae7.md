---
type: FileRead
title: Inspect _profile_scoped handler in tui_gateway/server.py
description: grep of profile-scoping decorator plus adjacent terminal.cwd helpers
resource: agentmemory://observation/obs_mvwjkl7y_7f04afd34ae7
tags: ["profile scoping", "RPC handler decorator", "multi-profile multiplexing", "secret isolation across profiles", "session-bound profile_home", "terminal.cwd placeholder resolution", "fileread"]
timestamp: 2026-10-31T15:14:13.482633+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 7
confidence: 1
---
# Summary

Read the _profile_scoped decorator in tui_gateway/server.py to understand how RPC handlers resolve profile scope: explicit profile param first, then session_id-bound profile_home, then connection/launch fallback. This fixes cross-profile leakage of secrets and config writes (#107422, #85669) by binding the full runtime scope rather than only HERMES_HOME. Adjacent code defines terminal.cwd placeholder handling used to distinguish explicit workspaces from home-dir defaults.

## Facts
- _profile_scoped(handler) wraps a RPC handler (wrapper(rid, params)) to bind params['profile']'s full runtime scope (HERMES_HOME + secrets + terminal policy) around the handler.
- If params['profile'] is a non-empty string, profile_home is derived from _profile_home(profile).
- Otherwise it looks up _sessions[str(params['session_id'])] and uses session['profile_home'] if the session is a dict, else falls back to tui_gateway.ws_legacy_fallback.connection_profile_home().
- Scope is applied via the context manager _session_profile_runtime_scope({'profile_home': profile_home or None}).
- Home-only scoping was insufficient: get_secret stayed on the launch process's os.environ, so 'config.get full' for a secondary profile leaked the default profile's expanded secrets and 'config.set' published a secondary .env edit into the shared process env.
- Launch profile stays unscoped in single-profile processes (legacy os.environ precedence for systemd / 'op run' injection); once multiplexing is active it binds its own scope from env frozen at activation (_session_profile_runtime_scope), never ambient state a secondary context might poison (issue #107422).
- Session-bound RPCs without a 'profile' param (TUI and Desktop ambient dispatcher) previously caused config.set from a focused worker session to persist into the LAUNCH profile's config.yaml while the worker's stayed unchanged (issue #85669).
- _CWD_PLACEHOLDERS = {'.', 'auto', 'cwd'}; _configured_cwd_from_cfg(cfg) returns None for placeholders/missing/invalid terminal.cwd, else an absolute existing dir via os.path.abspath(os.path.expanduser(raw)).

## Concepts
- profile scoping
- RPC handler decorator
- multi-profile multiplexing
- secret isolation across profiles
- session-bound profile_home
- terminal.cwd placeholder resolution

## Files
- `tui_gateway/server.py`
- `tui_gateway/ws_legacy_fallback.py`
- `gateway/run.py`

_Importance: 7 · Confidence: 1_

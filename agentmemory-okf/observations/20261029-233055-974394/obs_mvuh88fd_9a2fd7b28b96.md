---
type: Search
title: Search for _str_param, _hermes_home, and _current_profile_name in TUI gateway
description: Inspection of hermes-agent tui_gateway modules
resource: agentmemory://observation/obs_mvuh88fd_9a2fd7b28b96
tags: ["parameter normalization", "profile resolution", "hermes home", "TUI gateway", "search"]
timestamp: 2026-10-30T04:33:05.446251+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

Searched the TUI gateway code for parameter parsing helpers and profile/home resolution. Found _str_param and _flag utilities in methods_session.py, the import-time _hermes_home capture and dotenv loading in server.py, and _current_profile_name fallback logic. This confirms where session params are normalized and how the active profile is resolved for the gateway.

## Facts
- _str_param(params, key, default="") defined at line 48 in tui_gateway/methods_session.py: returns str(params.get(key) or "").strip() or default
- _flag(params, name) defined at line 53 in tui_gateway/methods_session.py: returns is_truthy_value(params.get(name, False))
- _hermes_home assigned at line 56 in tui_gateway/server.py from _HERMES_HOME_AT_IMPORT = get_hermes_home()
- load_hermes_dotenv called with hermes_home=_hermes_home and project_env .env
- _current_profile_name() defined at line 1471 in tui_gateway/server.py; imports get_active_profile_name from hermes_cli.profiles; returns "default" on exception

## Concepts
- parameter normalization
- profile resolution
- hermes home
- TUI gateway

## Files
- `tui_gateway/methods_session.py`
- `tui_gateway/server.py`

_Importance: 3 · Confidence: 1_

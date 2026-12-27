---
type: FileRead
title: Inspected webapp_listener.py structure and functions
description: /home/davec/.hermes/hermes-agent/gateway/webapp_listener.py
resource: agentmemory://observation/obs_mxyfbmhg_94b2b2ae4527
tags: ["FastAPI webapp listener", "session token management", "listener planning", "fileread"]
timestamp: 2026-12-22T08:10:13.780924+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 3
confidence: 1
---
# Summary

Ran grep to map the structure of webapp_listener.py, revealing its listener planning, session-token management, host/address resolution, bundle handling, and control-verb registration. No errors occurred; output was truncated mid-listing.

## Facts
- File defines WebappSettings, TOKEN_PATH = Path("webapp") / "session-token", and browser_session_token() which reads/writes a 0o600-mode token file
- Functions include listener_plan, use_own_sign_in, parse_listen_address, resolve_listen_override, scoped_listen_override, bind, webapp_settings, off
- Host/network helpers: _bare_host, _canonical_host, _local_only, _public_url, _is_loopback, _is_wildcard, _specific_address, loopback_companion, bind_origin, dial_host, dial_origin
- Bundle helpers: bundle_stale_reason, bundle_missing_reason, _bundle_missing, _one_use_links_work
- register_control_verbs exposes serving, webapp_status, webapp_launch, webapp_sign_out; webapp_launch imports LAUNCH_TICKET_TTL_SECONDS and launch_url from hermes_cli.web_routers.webapp
- Token validation uses _TOKEN_FORMAT.fullmatch and _readable_by_other_users; secrets redacted in output

## Concepts
- FastAPI webapp listener
- session token management
- listener planning

## Files
- `/home/davec/.hermes/hermes-agent/gateway/webapp_listener.py`

_Importance: 3 · Confidence: 1_

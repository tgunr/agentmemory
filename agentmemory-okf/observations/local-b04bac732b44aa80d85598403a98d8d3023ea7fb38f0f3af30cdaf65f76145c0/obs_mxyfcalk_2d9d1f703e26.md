---
type: CommandRun
title: Inspect session token file size and web_server.py token handling
description: Debugging session-token auth in hermes web server
resource: agentmemory://observation/obs_mxyfcalk_2d9d1f703e26
tags: ["session token auth", "loopback session token", "SSH session token", "commandrun"]
timestamp: 2026-12-22T08:10:45.032242+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 3
confidence: 1
---
# Summary

A debugging command checked the session-token file size (44 bytes) and grepped web_server.py for all session-token references. The codebase has layered token auth: loopback matching, Bearer/header/query-param validation, and SSH-isolated desktop session tokens.

## Facts
- ~/.hermes/webapp/session-token exists and is 44 bytes
- web_server.py imports resolve_session_token from hermes_cli.web_server_session_token
- Token validation supports header, Bearer auth, and query param "token"
- Functions: _has_valid_session_token, matches_loopback_session_token, _apply_ssh_session_token
- SSH session token support via ssh_session_token/ssh_owner_nonce params and _desktop_loopback_auth_exempt

## Concepts
- session token auth
- loopback session token
- SSH session token

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server.py`
- `/home/davec/.hermes/webapp/session-token`

_Importance: 3 · Confidence: 1_

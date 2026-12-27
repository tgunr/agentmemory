---
type: FileRead
title: WebSocket auth and chat PTY argv in web_server_chat.py
description: Read lines 250-319 covering WS credential handling and chat process environment
resource: agentmemory://observation/obs_mufd0tvz_967949e5546b
tags: ["WebSocket authentication", "ticket-based credentials", "HMAC session token comparison", "chat PTY environment", "profile scoping", "fileread"]
timestamp: 2026-09-24T09:59:06.572773+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

The read examined WebSocket authentication paths and the environment used to launch the chat PTY. It shows credentials are consumed and identity-limited before admission, and that profile/workspace configuration affects how the chat process is spawned.

## Facts
- The read covers /Users/davec/.hermes/hermes-agent/hermes_cli/web_server_chat.py around lines 250-319, with output truncated after line 319.
- WebSocket admission uses _ws_auth_reason, and _ws_auth_ok returns true only when the reason is None.
- Identity is stamped on the websocket as _hermes_auth_identity with only user_id and provider; minted_at is intentionally excluded from the identity contract.
- An internal query parameter is consumed via consume_internal_credential; invalid internal credentials return internal_invalid.
- Gateway WS tickets can come from the subprotocol or the ticket query parameter; accepted subprotocol is set to the stable public gateway protocol so the ticket-bearing credential is not reflected or retained.
- A bot-desktop display ticket presented for gateway login raises TicketInvalid because display tickets are watch-only and cannot double as login credentials.
- Fallback uses the token query parameter compared with hmac.compare_digest against _SESSION_TOKEN; mismatch returns token_mismatch.
- _resolve_chat_argv resolves argv, cwd, and env for the chat PTY; HERMES_TUI_RESUME carries resume because ui-tui does not parse argv.
- HERMES_TUI_GATEWAY_URL attaches to the current process gateway but is skipped for profile-scoped chats because those spawn under the dashboard profile.
- Profile scoping points HERMES_HOME at the profile directory, matching hermes -p behavior; workspace_cwd becomes HERMES_CWD for a fresh chat and HERMES_TUI_CWD for the TUI session cwd.

## Concepts
- WebSocket authentication
- ticket-based credentials
- HMAC session token comparison
- chat PTY environment
- profile scoping

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_chat.py`

_Importance: 3 · Confidence: 1_

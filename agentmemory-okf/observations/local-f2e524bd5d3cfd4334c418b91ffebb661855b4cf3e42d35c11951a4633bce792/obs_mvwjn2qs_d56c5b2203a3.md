---
type: CommandRun
title: Mapped connect_gateway callers and gateway bootstrap
description: Inspected gateway_client.py and its call sites in the Hermes agent repository
resource: agentmemory://observation/obs_mvwjn2qs_d56c5b2203a3
tags: ["Python asyncio", "WebSocket gateway client", "connect_gateway", "proxy bypass for loopback", "gateway runtime lifecycle", "profile homes and symlinked locks", "WebSocket subprotocol negotiation", "discovery and session tickets", "commandrun"]
timestamp: 2026-10-31T15:16:09.498791+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 6
confidence: 1
---
# Summary

The command inspected how Hermes clients connect to the gateway and how gateway_client.py establishes a connection. It mapped eight non-test call sites and captured the startup, ticket, WebSocket, and error-handling paths, which are useful for diagnosing gateway availability and connection failures.

## Facts
- grep found 8 non-test uses of async with connect_gateway across 7 files: sessions_adopt.py:69 passes max_size=_DESKTOP_ATTACHMENT_WS_MAX_BYTES; sessions_owner.py:30 passes endpoint; kanban_worker_client.py:78 uses defaults; gateway_chat.py:172 uses defaults; sessions_discard.py:38 uses defaults; web_server_sessions.py:252 passes endpoint and subject; cron/scheduler_authority.py:128 and :192 use defaults.
- In gateway_client.py lines 340-420, when remote is set it must be a ws or wss URL with a hostname, otherwise GatewayClientError is raised with no local fallback.
- For local connections it uses gateway_profile_home(get_hermes_home()), calls ensure_gateway_runtime(home, idle_exit=True) in a thread, and requires an attachable result unless refuse_restart_wait permits waiting for ready.
- Runtime failures become GatewayUnavailableError; runtime_exited includes the startup detail as Gateway could not start: detail, while other states format as Gateway state: reason_code or not_ready plus detail.
- It obtains a session ticket via _session_ticket(home, endpoint, policy), maps DiscoveryError to GatewayUnavailableError with state inaccessible and a bounded detail, then derives url and protocols via gateway_ws_target.
- The websocket connect uses open_timeout=10, proxy=None, and subprotocols=protocols; a mismatched subprotocol raises GatewayClientError for update/restart, and OSError/TimeoutError become GatewayClientError Gateway connection failed; no local fallback.
- Comments state the gateway is a loopback or explicitly named peer and must bypass user HTTP(S) proxies because websockets 14+ can apply proxy settings and delay localhost connections by about 10 seconds.
- Idle-exit behavior: a started gateway daemon exits when idle with no client, adapter, cron/kanban work, or admission, so the next client starts a fresh one; per-task overlay homes are served by the profile named by a symlinked lock, issue 138949.

## Concepts
- Python asyncio
- WebSocket gateway client
- connect_gateway
- proxy bypass for loopback
- gateway runtime lifecycle
- profile homes and symlinked locks
- WebSocket subprotocol negotiation
- discovery and session tickets
- error mapping

## Files
- `hermes_cli/gateway_client.py`
- `hermes_cli/sessions_adopt.py`
- `hermes_cli/sessions_owner.py`
- `hermes_cli/kanban_worker_client.py`
- `hermes_cli/gateway_chat.py`
- `hermes_cli/sessions_discard.py`
- `hermes_cli/web_server_sessions.py`
- `cron/scheduler_authority.py`

_Importance: 6 · Confidence: 1_

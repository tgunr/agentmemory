---
type: CommandRun
title: Located ticket-related functions in Hermes gateway and client
description: Search for ticket function definitions in Hermes gateway/client sources
resource: agentmemory://observation/obs_mvwjmcw2_6c737efa74c7
tags: ["WebSocket session tickets", "ticket redemption", "gateway client authentication", "control socket snapshot publishing", "commandrun"]
timestamp: 2026-10-31T15:15:35.997601+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 2
confidence: 1
---
# Summary

A grep search for ticket-related function definitions across the Hermes gateway and client sources returned seven matches with exit code 0. The matches cover WebSocket target construction, session ticket creation and redemption, restart-wait socket handling, and snapshot publishing. This maps key ticket flow entry points for further tracing.

## Facts
- Ran a recursive grep from ~/.hermes/hermes-agent for function definitions matching "def .*ticket" across gateway/local_bootstrap*.py, hermes_cli/gateway_client.py, and gateway/*.py, limiting output to first 20 matches and suppressing stderr.
- hermes_cli/gateway_client.py:39 defines gateway_ws_target(endpoint, ticket).
- hermes_cli/gateway_client.py:273 defines _session_ticket(home: Path, endpoint, *, purpose="interactive", scope=None, subject=None).
- gateway/control_socket.py:369 defines _session_ticket(self, request: dict, peer_subject: Optional[str]) and returns a dict.
- gateway/drain_control.py:67 defines restart_wait_socket_ticket(runner, method, path, query) and returns a bool.
- gateway/run_api.py:340 defines _restart_wait_socket_ticket(runner, scope) and returns a bool.
- gateway/runtime_bootstrap.py:58 defines redeem(self, ticket, *, profile_id, purpose) and returns a dict.
- gateway/session_control_actions.py:131 defines _publish_snapshot(authority, live, session_id, snapshot, ticket, *, only_if_present, only_if_changed).
- Command exit code was 0 with no error output.

## Concepts
- WebSocket session tickets
- ticket redemption
- gateway client authentication
- control socket snapshot publishing

## Files
- `hermes_cli/gateway_client.py`
- `gateway/control_socket.py`
- `gateway/drain_control.py`
- `gateway/run_api.py`
- `gateway/runtime_bootstrap.py`
- `gateway/session_control_actions.py`

_Importance: 2 · Confidence: 1_

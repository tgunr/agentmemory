---
type: CommandRun
title: Read gateway_client.py lines 250-340: session ticket bootstrap and restart-wait handling
description: Inspected ~/.hermes/hermes-agent/hermes_cli/gateway_client.py to understand how gateway session tickets are minted and how restart waits are refused
resource: agentmemory://observation/obs_mvwjmfxd_4e149b53d912
tags: ["gateway bootstrap", "session ticket", "restart wait", "contextvars", "async context manager", "hermes CLI", "commandrun"]
timestamp: 2026-10-31T15:15:39.933395+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 5
confidence: 1
---
# Summary

The agent read a section of the Hermes gateway client source to understand bootstrap ticket flow and restart-wait behavior. The code shows legacy-owner compatibility, identity validation, and a contextvar guard that keeps machine pollers from attaching during a restart's after-turn wait. This is relevant for diagnosing gateway connection or restart issues.

## Facts
- Command ran sed -n '250,340p' on hermes_cli/gateway_client.py inside ~/.hermes/hermes-agent
- Defines _UNKNOWN_TICKET_PARAMS = "PermissionError: invalid bootstrap parameters", raised by owners older than the restart_wait feature
- _session_ticket(home, endpoint, purpose="interactive", scope=None, subject=None, refuse_restart_wait=False) builds a JSON request with protocol 1, id 1, verb "session-ticket", and params profile_id, instance_id, purpose, plus optional scope, subject, and restart_wait="refuse"
- Calls private_control_query (via gateway_runtime.control_home_for to resolve the per-endpoint control home); on the legacy refusal it strips restart_wait and retries, avoiding stranding the caller until restart
- Validates the granted identity against profile_id, instance_id, runtime_protocol 1 and a non-empty string ticket; any mismatch raises GatewayClientError("Gateway bootstrap identity changed; retry launch")
- Defines _REFUSE_RESTART_WAIT as a contextvars.ContextVar[bool] defaulting to False
- outside_restart_wait() is a contextmanager that sets _REFUSE_RESTART_WAIT to True and resets it on exit; connect_gateway is an @asynccontextmanager async function that respects it so clients never attach to an owner in its restart after-turn wait

## Concepts
- gateway bootstrap
- session ticket
- restart wait
- contextvars
- async context manager
- hermes CLI

## Files
- `~/.hermes/hermes-agent/hermes_cli/gateway_client.py`

_Importance: 5 · Confidence: 1_

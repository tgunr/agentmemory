---
type: CommandRun
title: Found GatewayUnavailableError exception class in gateway client
description: Searched hermes-cli Python files for gateway error definitions
resource: agentmemory://observation/obs_mxm9ofug_2074ed075746
tags: ["Python exception class", "gateway client error handling", "GatewayUnavailableError", "commandrun"]
timestamp: 2026-12-13T19:58:59.896918+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal search in the hermes-agent repository located the GatewayUnavailableError exception class in hermes_cli/gateway_client.py. The class indicates the gateway client found no ready owner to dial, with state values such as draining or starting past deadline, and carries optional state and reason_code attributes. This documents the error contract for unavailable gateway runtime situations.

## Facts
- Ran grep in ~/.hermes/hermes-agent for "Gateway starting" (no matches outside tests) and for class GatewayUnavailableError with 20 following lines
- GatewayUnavailableError defined at ./hermes_cli/gateway_client.py:128, extends GatewayClientError
- Docstring: raised when no ready owner to dial; state is ensure_gateway_runtime's verdict (draining while an update holds install, starting past deadline); nothing was submitted
- __init__(self, message, state, reason_code=None) stores self.state and self.reason_code
- Command exit code 0, no error

## Concepts
- Python exception class
- gateway client error handling
- GatewayUnavailableError

## Files
- `./hermes_cli/gateway_client.py`

_Importance: 5 · Confidence: 1_

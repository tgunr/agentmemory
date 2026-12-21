---
type: CommandRun
title: Located GatewayClient and related RPC error classes in gateway_client.py
description: grep of ~/.hermes/hermes-agent/hermes_cli/gateway_client.py for GatewayClient symbols
resource: agentmemory://observation/obs_mvwjnci6_f61ae10e7af9
tags: ["Python", "WebSocket client", "RPC error handling", "async context manager", "Hermes gateway client", "commandrun"]
timestamp: 2026-10-31T15:16:22.155267+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 2
confidence: 1
---
# Summary

A terminal grep searched the Hermes agent gateway client source for GatewayClient-related classes and methods. The results show a Python client with custom ValueError-based RPC errors, bounded reason and data helpers, and an async GatewayClient using a websocket connection. This establishes the symbols and line locations for further gateway client work.

## Facts
- GatewayClientError is at line 48 and subclasses ValueError.
- GatewayRPCError is at line 58, subclasses GatewayClientError, and defines __init__(reason, code=None, data=None) at line 64.
- Helper functions include _bounded_reason at line 70, _bounded_error_data at line 74, and a nested scalar at line 77.
- rpc_error is defined at line 92.
- GatewayUnavailableError is at line 104, subclasses GatewayClientError, and defines __init__(message, state, reason_code=None) at line 108.
- GatewayClient is at line 152 and defines __init__(websocket) at line 153.
- GatewayClient methods include _read_on at line 160, async _deliver(frame, size) at line 168, async __aenter__ at line 180, async __aexit__(*exc) at line 184, and async _read at line 189.
- The grep was limited by head -20 and exited with code 0 and no error.

## Concepts
- Python
- WebSocket client
- RPC error handling
- async context manager
- Hermes gateway client

## Files
- `~/.hermes/hermes-agent/hermes_cli/gateway_client.py`

_Importance: 2 · Confidence: 1_

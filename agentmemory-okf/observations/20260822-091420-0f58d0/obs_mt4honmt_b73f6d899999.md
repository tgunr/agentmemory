---
type: discovery
title: Probed local gateway RPC methods on port 55254
description: Terminal command tested 7 JSON-RPC method names against 127.0.0.1:55254; all were rejected
resource: agentmemory://observation/obs_mt4honmt_b73f6d899999
tags: ["JSON-RPC 2.0", "local gateway RPC probing", "method discovery / method enumeration", "socket connection localhost", "discovery"]
timestamp: 2026-08-22T14:44:26.401917+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A terminal script opened a socket to localhost on port 55254 and sent JSON-RPC requests for several guessed gateway method names. All seven failed with "Method not found", meaning the service is alive but the expected method names are wrong. The agent should discover the actual RPC surface (e.g. via docs, listing endpoint, or error hints) before attempting to dispatch commands through it.

## Facts
- TCP connection to 127.0.0.1:55254 succeeded, so a JSON-RPC gateway is listening locally
- Tested methods: system.ping, hermes.version, gateway.health, command.dispatch, slash.exec, gateway.getConfig, config.get
- Every method returned a JSON-RPC 2.0 error with message "Method not found: Unknown method: <method>"
- Response envelope uses jsonrpc 2.0 with an id and an error object containing a message field
- Command exited with code 0 despite all method lookups failing

## Concepts
- JSON-RPC 2.0
- local gateway RPC probing
- method discovery / method enumeration
- socket connection localhost

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Gateway JSON-RPC and Unix socket probe
description: Diagnostic attempt to control the local chat gateway via HTTP JSON-RPC and a Unix socket.
resource: agentmemory://observation/obs_mtlonzid_0c40edecc7ce
tags: ["JSON-RPC", "Unix domain socket", "local gateway", "commandrun"]
timestamp: 2026-09-03T15:31:57.442629+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

The agent tried to drive the local chat gateway through HTTP JSON-RPC and then inspect its Unix socket using shell primitives. The HTTP call returned no visible response, and socket access failed because shell redirection is not a valid Unix socket client.

## Facts
- A POST to http://127.0.0.1:8787/ with JSON-RPC method "help" produced empty output in the captured result.
- Accessing /Users/davec/.hermes/gateway.sock via shell redirection or dd failed with "Operation not supported on socket".
- The Unix socket cannot be manipulated directly with ordinary shell file redirection; a protocol-aware client is required.

## Concepts
- JSON-RPC
- Unix domain socket
- local gateway

## Files
- `/Users/davec/.hermes/gateway.sock`

_Importance: 2 · Confidence: 1_

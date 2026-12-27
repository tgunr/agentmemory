---
type: discovery
title: Gateway socket protocol inspection
description: Probed /Users/davec/.hermes/gateway.sock via nc -U to learn its RPC verbs
resource: agentmemory://observation/obs_mtlof6zw_f5d4a83ad70c
tags: ["Unix domain socket", "nc -U", "JSON-RPC", "Hermes gateway protocol", "socket communication", "discovery"]
timestamp: 2026-09-03T15:25:07.241047+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 6
confidence: 1
---
# Summary

A terminal command probed the local Hermes gateway Unix socket to understand its protocol. Direct file reads fail because it is a socket, but sending JSON over nc -U revealed a version-1 RPC protocol with three supported verbs: identify, pause-for-update, and status. This is useful for building clients that talk to the gateway.

## Facts
- Socket path: /Users/davec/.hermes/gateway.sock; direct reading with cat fails with "Operation not supported on socket"
- Unix socket communication works via /usr/bin/nc with the -U flag
- JSON-RPC ping returned: {"ok": false, "error": "unknown verb: None", "protocol": 1, "supported_verbs": ["identify", "pause-for-update", "status"]}
- The gateway expects a named verb field rather than a generic method field

## Concepts
- Unix domain socket
- nc -U
- JSON-RPC
- Hermes gateway protocol
- socket communication

## Files
- `/Users/davec/.hermes/gateway.sock`

_Importance: 6 · Confidence: 1_

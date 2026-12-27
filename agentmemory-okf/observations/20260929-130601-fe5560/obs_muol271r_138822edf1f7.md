---
type: discovery
title: Desktop gateway connection uses Unix control socket, not TCP port
description: Investigated apps/desktop/src/lib/gateway-connection.ts and gateway logs
resource: agentmemory://observation/obs_muol271r_138822edf1f7
tags: ["Unix socket", "gateway control socket", "multiplex profile", "desktop gateway connection", "discovery"]
timestamp: 2026-09-30T20:54:02.797498+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Investigated how the desktop app connects to the gateway. The desktop client (gateway-connection.ts) has no TCP/localhost port configuration, and gateway logs confirm it exposes only a Unix control socket at /Users/davec/.hermes/gateway.sock. This means desktop-to-gateway communication is local socket-based, not a WebSocket/TCP port connection.

## Facts
- grep for 'desktop' in /Users/davec/.hermes/hermes-agent/entry.py returned no matches
- apps/desktop/src/lib/gateway-connection.ts contains no localhost:port or 127.0.0.1:port references
- Gateway control socket listens at /Users/davec/.hermes/gateway.sock (Unix socket)
- Gateway runs in multiplex mode serving profile 'designer' with control-socket transport
- No TCP/WebSocket port found; desktop connects via Unix control socket rather than ws://

## Concepts
- Unix socket
- gateway control socket
- multiplex profile
- desktop gateway connection

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/gateway-connection.ts`
- `/Users/davec/.hermes/logs/gateway.log`

_Importance: 5 · Confidence: 1_

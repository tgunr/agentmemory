---
type: discovery
title: RPC endpoint on port 54331 is an HTTP server, not raw TCP JSON-RPC
description: Probe script sent raw JSON-RPC over socket and received HTTP 400 from uvicorn
resource: agentmemory://observation/obs_mvwot8ow_7e3dcff94df9
tags: ["JSON-RPC over HTTP", "uvicorn HTTP server", "raw TCP socket probe", "discovery"]
timestamp: 2026-10-31T17:40:55.229053+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was created and run to probe a JSON-RPC service on port 54331 using raw TCP sockets. The server responded with HTTP 400 Bad Request from uvicorn, indicating the endpoint is an HTTP server requiring HTTP-framed requests rather than raw JSON-RPC over TCP. This matters because any client must speak HTTP (likely with JSON-RPC in the body) rather than sending bare JSON messages.

## Facts
- Script /tmp/rpc_probe2.py connects to 127.0.0.1:54331 via raw socket and sends JSON-RPC 2.0 requests without HTTP framing
- Both probes (projects.list, session.cwd.set) returned "HTTP/1.1 400 Bad Request" with body "Invalid HTTP request received." from server "uvicorn"
- Port 54331 is running an uvicorn HTTP server that expects proper HTTP request framing, not raw JSON over TCP
- Exit code was 0; no Python errors, only HTTP-level rejection from the server

## Concepts
- JSON-RPC over HTTP
- uvicorn HTTP server
- raw TCP socket probe

## Files
- `/tmp/rpc_probe2.py`

_Importance: 5 · Confidence: 1_

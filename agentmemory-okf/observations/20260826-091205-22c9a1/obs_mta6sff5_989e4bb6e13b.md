---
type: FileRead
title: Inspect gateway control socket implementation
description: Reading control_socket.py to understand socket path resolution logic
resource: agentmemory://observation/obs_mta6sff5_989e4bb6e13b
tags: ["Unix domain sockets", "Named pipes", "Path resolution", "JSON-line protocol", "sun_path limit", "fileread"]
timestamp: 2026-08-26T14:26:03.663086+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

The user examined the control socket implementation to understand how the gateway manages communication endpoints across different operating systems and path length constraints. This reveals the fallback mechanism using pointer files for long paths.

## Facts
- The gateway uses Unix domain sockets (gateway.sock) on POSIX and named pipes on Windows.
- Max Unix path length is constrained to 100 bytes to accommodate sun_path limits.
- If the default socket path in the user's home directory is too long, it falls back to a temporary directory and uses a pointer file (gateway.sock.path) to communicate the location.
- Request/response protocol uses single JSON lines with limits: 64KB for requests and 512KB for responses.
- _home_hash uses SHA256 of the canonical home path (first 16 chars) for unique identification.

## Concepts
- Unix domain sockets
- Named pipes
- Path resolution
- JSON-line protocol
- sun_path limit

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/control_socket.py`

_Importance: 5 · Confidence: 1_

---
type: FileRead
title: Extracted control socket request handling code
description: Lines 380-470 of control_socket.py via sed
resource: agentmemory://observation/obs_mxyf6o71_83160fcba943
tags: ["JSON request/response control protocol", "authenticated private handlers", "atexit-safe socket file cleanup", "hermes-gateway control socket", "fileread"]
timestamp: 2026-12-22T08:06:22.717366+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

Read lines 380-470 of the Hermes gateway control socket implementation to inspect the request dispatch and file cleanup logic. The code reveals a JSON-over-socket control protocol with authenticated private verbs, profile resolution, session tickets, and safe atexit file cleanup using inode identity verification.

## Facts
- File path: /home/davec/.hermes/hermes-agent/gateway/control_socket.py
- cleanup_files() performs best-effort removal of socket and pointer files, atexit-safe, using lstat + st_dev/st_ino identity checks before unlink
- handle_request_line() processes one JSON request line into one JSON response line, never raises, shared by POSIX + pipe transports
- Private handlers require authenticated requests: peer_subject present, protocol == 1, exact key set {protocol, verb, id, params}, params must be dict
- Supported verbs include resolve-profile, session-ticket, and registered _handlers; unknown verbs return ok: False with supported_verbs list
- CONTROL_PROTOCOL_VERSION is included in all responses; params handling distinguishes verbs with vs without params parameter via inspect.signature

## Concepts
- JSON request/response control protocol
- authenticated private handlers
- atexit-safe socket file cleanup
- hermes-gateway control socket

## Files
- `/home/davec/.hermes/hermes-agent/gateway/control_socket.py`

_Importance: 5 · Confidence: 1_

---
type: FileRead
title: Read gateway control socket implementation
description: Read of /home/davec/.hermes/hermes-agent/gateway/control_socket.py covering local gateway transport and protocol constants
resource: agentmemory://observation/obs_mxyf3f2q_25d35b719e41
tags: ["gateway control socket", "Unix domain socket", "Windows named pipe", "JSON line protocol", "local coordination", "XDG_RUNTIME_DIR", "protocol versioning", "fileread"]
timestamp: 2026-12-22T08:03:50.930704+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 2
confidence: 1
---
# Summary

The agent read the gateway control socket module to understand how the gateway exposes a local, versioned JSON coordination interface. The key design is that socket/pipe ACLs provide authentication and a valid identify response proves liveness, with documented limits and fallback behavior.

## Facts
- File is the gateway-owned local coordination surface: a local-only socket answering versioned JSON verbs such as identify, status, resolve-profile, and session-ticket.
- A connectable socket with a well-formed identify answer is treated as liveness; no PID-reuse heuristics are used.
- Authentication/access boundary is filesystem or pipe ACLs, not a TCP port.
- POSIX default is $HERMES_HOME/gateway.sock, or a temp-dir socket plus a gateway.sock.path pointer when the home path exceeds sun_path or the filesystem refuses sockets.
- Windows uses a named pipe named by hashing HERMES_HOME: \\.\pipe\hermes-gateway-<hash>.
- Wire contract: one request per connection, one JSON line in and one JSON line out, then the server closes; consumers prefer the socket and fall back to the state-file/scan layer when it does not answer.
- Constants include CONTROL_PROTOCOL_VERSION=1, _MAX_UNIX_PATH=100, _MAX_REQUEST_BYTES=64*1024, _MAX_RESPONSE_BYTES=512*1024, and _DEFAULT_CLIENT_TIMEOUT=2.0.
- UPDATE_PAUSE_HANDLER_WAIT_SECONDS=5.0, with UPDATE_PAUSE_CLIENT_TIMEOUT set to handler wait plus the default client timeout.
- Socket-unsupported handling includes EOPNOTSUPP and ENOTSUP for filesystems such as Docker Desktop virtiofs bind mounts and stale AF_UNIX sockets; EADDRINUSE is not treated as unsupported so a live sibling fails loudly.
- _home_hash returns the first 16 hex characters of a SHA-256 over the normalized, resolved home path; windows_pipe_name builds the per-HERMES_HOME pipe name from it.
- _private_runtime_dir uses XDG_RUNTIME_DIR only when it is an absolute directory owned by the current user with no group/other access.
- The read used limit=120 and the returned content was truncated during partial function definitions.

## Concepts
- gateway control socket
- Unix domain socket
- Windows named pipe
- JSON line protocol
- local coordination
- XDG_RUNTIME_DIR
- protocol versioning

## Files
- `/home/davec/.hermes/hermes-agent/gateway/control_socket.py`

_Importance: 2 · Confidence: 1_

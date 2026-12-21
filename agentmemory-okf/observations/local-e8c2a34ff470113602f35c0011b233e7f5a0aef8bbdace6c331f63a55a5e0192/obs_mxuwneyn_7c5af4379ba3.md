---
type: Search
title: Located api_server host/port defaults and listen_address logic
description: grep in gateway/platforms/api_server.py for DEFAULT_HOST/DEFAULT_PORT and listen_address
resource: agentmemory://observation/obs_mxuwneyn_7c5af4379ba3
tags: ["api_server configuration precedence", "listen_address", "host/port defaults", "environment variable fallback", "config.yaml platforms.api_server", "_coerce_port", "MAX_REQUEST_BYTES", "CLI restart address binding", "search"]
timestamp: 2026-12-19T21:04:12.671510+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 4
confidence: 1
---
# Summary

Grepped gateway/platforms/api_server.py to inspect how the API server resolves its bind address. The module defines DEFAULT_HOST 127.0.0.1 and DEFAULT_PORT 8642, and listen_address() applies config.yaml platforms.api_server values before env fallbacks, fixing a prior bug (#91547) where the CLI restart path waited on the wrong port. MAX_REQUEST_BYTES is set to 10 MB for long tool-call conversations, with proactive sends to stay under clients' 20-second idle timeouts.

## Facts
- DEFAULT_HOST = "127.0.0.1" (line 171)
- DEFAULT_PORT = 8642 (line 172)
- listen_address(extra: dict[str, Any]) -> tuple[str, int] (line 176) returns the host/port the adapter binds
- Precedence: config.yaml platforms.api_server "host"/"port" wins over env vars API_SERVER_HOST / API_SERVER_PORT, which fall back to DEFAULT_HOST / DEFAULT_PORT
- host = extra.get("host", os.getenv("API_SERVER_HOST", DEFAULT_HOST)); raw_port from extra.get("port") else os.getenv("API_SERVER_PORT", str(DEFAULT_PORT)); returned via _coerce_port(raw_port, DEFAULT_PORT)
- Shared with the CLI restart path, which must wait on the same address the replacement process will bind; env-only reading previously missed config.yaml ports (issue #91547)
- MAX_REQUEST_BYTES = 10_000_000 (10 MB) to accommodate long agent conversations with tool calls (line 187)
- Comment notes sending data before remote API clients' common 20-second idle deadline
- Adapter usage: self._host, self._port = listen_address(extra) at line 1026

## Concepts
- api_server configuration precedence
- listen_address
- host/port defaults
- environment variable fallback
- config.yaml platforms.api_server
- _coerce_port
- MAX_REQUEST_BYTES
- CLI restart address binding

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 4 · Confidence: 1_

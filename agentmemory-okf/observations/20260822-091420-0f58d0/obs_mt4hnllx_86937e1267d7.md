---
type: CommandRun
title: Probed local JSON-RPC server on port 55254 with HTTP GET
description: Raw TCP probe to 127.0.0.1:55254 returned a JSON-RPC 2.0 parse error instead of an HTTP response
resource: agentmemory://observation/obs_mt4hnllx_86937e1267d7
tags: ["JSON-RPC 2.0", "raw TCP socket", "protocol detection", "parse error code -32700", "local port probing", "commandrun"]
timestamp: 2026-08-22T14:43:37.122217+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A diagnostic probe was sent to a local TCP server on port 55254 using an HTTP GET request to determine its protocol. The server replied with a JSON-RPC 2.0 parse error, revealing that it expects JSON-RPC framed messages rather than HTTP. This guides the next step toward sending a valid JSON-RPC request payload over the raw socket.

## Facts
- Target endpoint is 127.0.0.1:55254 (localhost, TCP port 55254)
- Sending an HTTP GET / request with Host header over raw TCP returned a JSON-RPC 2.0 error response, not HTTP headers
- Response contained error code -32700 with message "Parse error: Invalid JSON: Invalid message format" and data.detail "Invalid message format"
- Server includes a JSON-RPC "id" (969BCDD6-B64D-47CA-B1B6-599BCCA3FF9E) and "jsonrpc":"2.0" in the response
- Conclusion: the service speaks JSON-RPC 2.0 over raw TCP and expects framed JSON-RPC messages, so plain HTTP GET requests are invalid
- Command exited with code 0; the 5-second socket timeout was sufficient to connect and receive a response

## Concepts
- JSON-RPC 2.0
- raw TCP socket
- protocol detection
- parse error code -32700
- local port probing

## Files
- `127.0.0.1:55254`

_Importance: 5 · Confidence: 1_

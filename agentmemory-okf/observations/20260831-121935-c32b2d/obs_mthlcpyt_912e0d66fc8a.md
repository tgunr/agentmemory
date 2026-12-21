---
type: Error
title: UnicodeEncodeError sending Bearer token with em dash in HTTP header
description: Python urllib request to localhost:3111 AgentMemory API failed before reaching server
resource: agentmemory://observation/obs_mthlcpyt_912e0d66fc8a
tags: ["HTTP header latin-1 encoding", "Bearer token authentication", "UnicodeEncodeError", "error"]
timestamp: 2026-08-31T18:48:08.305055+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

A Python script attempted to query the AgentMemory API using a Bearer token read from ~/.agentmemory/.env. The request failed before reaching the server because http.client cannot encode the Authorization header value as latin-1 — the token contains an em dash (U+2014), which is outside the latin-1 range. This shows that secrets used in HTTP headers must be ASCII/latin-1 safe.

## Facts
- Python script read Bearer secret from ~/.agentmemory/.env and called GET http://localhost:3111/agentmemory/memories?limit=2&latest=true
- Request failed with UnicodeEncodeError: 'latin-1' codec can't encode character '\u2014' (em dash) at position 371 in http.client.putheader
- HTTP header values must be latin-1/ISO-8859-1 encodable; the token contains a non-latin-1 em dash character
- Traceback path: urllib.request.urlopen -> http.client.HTTPConnection.request -> putheader -> one_value.encode('latin-1')
- Terminal exit_code reported as 0 despite the Python traceback

## Concepts
- HTTP header latin-1 encoding
- Bearer token authentication
- UnicodeEncodeError

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_

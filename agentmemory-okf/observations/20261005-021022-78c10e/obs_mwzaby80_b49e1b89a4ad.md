---
type: CommandRun
title: Checked port 5002 listeners and health endpoints
description: Diagnostic curl/lsof probe of local server binding
resource: agentmemory://observation/obs_mwzaby80_b49e1b89a4ad
tags: ["IPv6-only socket", "localhost resolution", "health endpoint", "commandrun"]
timestamp: 2026-11-27T17:58:34.752314+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

The server is reachable over IPv6 but not IPv4, so the listening socket is effectively IPv6-only. This explains why localhost works while 127.0.0.1 does not.

## Facts
- Process python3.1 (PID 13004, user davec) listens on IPv6 wildcard TCP *:5002.
- http://[::1]:5002/health returns {"status":"ok"}.
- http://127.0.0.1:5002/health returns no response.
- http://localhost:5002/health returns {"status":"ok"}, indicating localhost resolves to IPv6.

## Concepts
- IPv6-only socket
- localhost resolution
- health endpoint

_Importance: 4 · Confidence: 1_

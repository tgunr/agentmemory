---
type: file_edit
title: Change default server bind host from 0.0.0.0 to :: for dual-stack
description: imgtagplus/server.py _server_host()
resource: agentmemory://observation/obs_mwzabdrz_fa4dc8001ad5
tags: ["dual-stack socket", "IPv6 bind host", "macOS Safari localhost resolution", "file_edit"]
timestamp: 2026-11-27T17:58:08.255703+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The _server_host() function in server.py was updated to default to "::" instead of "0.0.0.0" so the listener is dual-stack. This fixes connection refusals from Safari on macOS, which resolves localhost to IPv6 ::1 first. Loopback and IMGTAGPLUS_HOST overrides remain unchanged.

## Facts
- File modified: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
- Function _server_host() default changed from "0.0.0.0" to "::"
- Loopback mode (IMGTAGPLUS_LOOPBACK=1) still returns "127.0.0.1"
- IMGTAGPLUS_HOST env var still takes precedence when set
- Rationale: macOS Safari resolves localhost to IPv6 ::1 first; IPv4-only bind (0.0.0.0) refuses those connections
- Using :: makes the listener dual-stack on macOS

## Concepts
- dual-stack socket
- IPv6 bind host
- macOS Safari localhost resolution

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_

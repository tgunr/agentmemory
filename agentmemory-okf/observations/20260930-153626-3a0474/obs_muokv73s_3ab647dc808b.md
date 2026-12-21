---
type: file_write
title: Created imgtagplus server wildcard-bind verification script
description: Test script at /tmp/imgtagplus-bind-check.py checking that imgtagplus.server.start_server binds 0.0.0.0 on port 5099
resource: agentmemory://observation/obs_muokv73s_3ab647dc808b
tags: ["imgtagplus", "Python testing", "socket wildcard bind 0.0.0.0", "lsof TCP listening port check", "subprocess and threading", "file_write"]
timestamp: 2026-09-30T20:48:36.277928+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

A verification script was created to confirm the imgtagplus server binds all interfaces by default rather than only localhost. It starts the server on a fixed port and checks the listening socket with lsof. The test is intended to catch a regression where the server binds to 127.0.0.1 instead of a wildcard address.

## Facts
- Script inserts /Users/davec/Desktop/DXF/imgtagplus into sys.path and imports imgtagplus.server as s.
- Uses a daemon thread to call s.start_server(port=5099), then sleeps 4 seconds.
- Runs lsof -nP -iTCP:5099 -sTCP:LISTEN via subprocess and asserts output contains 0.0.0.0 or *:, printing WILDCARD-BIND-OK on success.
- File written is 572 bytes, lint status ok, verified true, resolved to /private/tmp/imgtagplus-bind-check.py.

## Concepts
- imgtagplus
- Python testing
- socket wildcard bind 0.0.0.0
- lsof TCP listening port check
- subprocess and threading

## Files
- `/tmp/imgtagplus-bind-check.py`
- `/private/tmp/imgtagplus-bind-check.py`

_Importance: 5 · Confidence: 1_

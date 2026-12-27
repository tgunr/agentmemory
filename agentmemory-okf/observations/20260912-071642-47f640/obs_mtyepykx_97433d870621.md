---
type: discovery
title: Local agentmemory viewer service on 127.0.0.1:3113
description: HTTP root returns 200 with "agentmemory viewer" HTML; /json and /json/version return 404
resource: agentmemory://observation/obs_mtyepykx_97433d870621
tags: ["agentmemory viewer", "local HTTP service discovery", "port 3113", "discovery"]
timestamp: 2026-09-12T13:14:33.675991+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A probe of the local node process on port 3113 showed its root path serves an "agentmemory viewer" HTML page, while the Chrome-style /json and /json/version endpoints do not exist. This indicates the process is a custom memory viewer rather than a browser debugging gateway.

## Facts
- 127.0.0.1:3113 is served by a node process (PID 13725) acting as an internal HTTP gateway
- GET http://127.0.0.1:3113/ returns 200 with HTML page titled "agentmemory viewer"
- GET http://127.0.0.1:3113/json returns 404 Not Found
- GET http://127.0.0.1:3113/json/version returns 404 Not Found
- Service appears to be a local viewer for agentmemory data, not a Chrome DevTools protocol endpoint

## Concepts
- agentmemory viewer
- local HTTP service discovery
- port 3113

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: git diff reveals server security and binding changes in imgtagplus
description: Ran git diff on /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
resource: agentmemory://observation/obs_muqighnl_964bceb9c5d4
tags: ["FastAPI middleware", "CORS / same-origin policy", "uvicorn host binding 0.0.0.0", "environment variable configuration", "LAN access", "commandrun"]
timestamp: 2026-10-02T05:16:43.230375+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 6
confidence: 1
---
# Summary

The command inspected uncommitted changes to imgtagplus/server.py. Two behavioral changes were found: the cross-origin security check was relaxed to allow same-origin (Host-header-matching) and loopback origins so LAN clients can use the UI, and the dev server now binds to all interfaces on port 5002 by default instead of 127.0.0.1:5000, overridable through IMGTAGPLUS_HOST, IMGTAGPLUS_PORT, and IMGTAGPLUS_LOOPBACK environment variables.

## Facts
- add_security_headers middleware now accepts loopback (localhost, 127.0.0.1, ::1) plus any origin whose hostname matches the request Host header, enabling LAN clients to reach the UI
- start_server default host changed from "127.0.0.1" to None, binding to 0.0.0.0 by default so the UI is reachable from other machines on the LAN
- default port changed from 5000 to 5002 because port 5000 is claimed by the macOS AirPlay Receiver
- Configuration via IMGTAGPLUS_HOST, IMGTAGPLUS_PORT, and IMGTAGPLUS_LOOPBACK=1 environment variables
- Working tree shows 30 files changed, 848 insertions, 310 deletions; server.py mtime is Sep 30 17:28:00 2026

## Concepts
- FastAPI middleware
- CORS / same-origin policy
- uvicorn host binding 0.0.0.0
- environment variable configuration
- LAN access

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 6 · Confidence: 1_

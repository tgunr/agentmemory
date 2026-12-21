---
type: file_edit
title: Changed default bind address from port 5000 to 5002 in API docs
description: docs/API.md patch: default bind address now 0.0.0.0:5002
resource: agentmemory://observation/obs_muooguiq_a99032afbd52
tags: ["default bind address configuration", "environment variable IMGTAGPLUS_PORT", "macOS AirPlay Receiver port reservation", "file_edit"]
timestamp: 2026-09-30T22:29:25.247338+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

Patched API.md to update the default bind address documentation from port 5000 to 5002, explaining that port 5000 is reserved by the macOS AirPlay Receiver. Added documentation that the port can be configured via --port or IMGTAGPLUS_PORT environment variable.

## Facts
- Modified /Users/davec/Desktop/DXF/imgtagplus/docs/API.md
- Default bind address changed from 0.0.0.0:5000 to 0.0.0.0:5002
- Reason: port 5000 is reserved by macOS AirPlay Receiver
- Port configurable via --port flag or IMGTAGPLUS_PORT env var
- Host override via IMGTAGPLUS_HOST; IMGTAGPLUS_LOOPBACK=1 binds 127.0.0.1 only
- Lint skipped: no linter for .md files

## Concepts
- default bind address configuration
- environment variable IMGTAGPLUS_PORT
- macOS AirPlay Receiver port reservation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/docs/API.md`

_Importance: 5 · Confidence: 1_

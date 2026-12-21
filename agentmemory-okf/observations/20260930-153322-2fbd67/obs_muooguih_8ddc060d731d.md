---
type: file_edit
title: Updated web UI default port in SPEC.md
description: imgtagplus documentation change from port 5000 to 5002
resource: agentmemory://observation/obs_muooguih_8ddc060d731d
tags: ["web UI port configuration", "environment variable configuration", "documentation update", "file_edit"]
timestamp: 2026-09-30T22:29:25.238215+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

A documentation patch updated SPEC.md to reflect that imgtagplus' local web UI now defaults to port 5002 instead of 5000, with configurability via CLI flag or environment variable. The change was made to avoid conflicting with the macOS AirPlay Receiver, which reserves port 5000.

## Facts
- Changed default web UI port from `0.0.0.0:5000` to `0.0.0.0:5002` in /Users/davec/Desktop/DXF/imgtagplus/SPEC.md
- Port is now configurable via `--port` flag or `IMGTAGPLUS_PORT` environment variable
- Default avoids port 5000 because macOS AirPlay Receiver reserves it
- Loopback-only mode still available via `IMGTAGPLUS_LOOPBACK=1`
- Patch applied successfully; lint skipped for .md files

## Concepts
- web UI port configuration
- environment variable configuration
- documentation update

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/SPEC.md`

_Importance: 5 · Confidence: 1_

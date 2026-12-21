---
type: file_edit
title: Added DEFAULT_SERVER_PORT constant set to 5002
description: imgtagplus/cli.py patched to avoid macOS AirPlay Receiver port 5000 conflict
resource: agentmemory://observation/obs_muooepng_f194297d26d8
tags: ["default server port configuration", "macOS AirPlay Receiver port 5000 conflict", "environment variable override IMGTAGPLUS_PORT", "file_edit"]
timestamp: 2026-09-30T22:27:45.625245+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

A patch inserted a DEFAULT_SERVER_PORT constant (5002) into cli.py, placed after the PID/STATE file path definitions. The change documents that port 5000 is occupied by macOS AirPlay Receiver on modern macOS, so the local default moved to 5002, overridable via IMGTAGPLUS_PORT or --port. Lint passed cleanly.

## Facts
- Added DEFAULT_SERVER_PORT = 5002 to /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py
- Comment explains port 5000 is taken by macOS AirPlay Receiver (ControlCenter) on modern macOS
- Port can be overridden via IMGTAGPLUS_PORT environment variable or --port flag
- Patch succeeded with lint status ok; only this file was modified

## Concepts
- default server port configuration
- macOS AirPlay Receiver port 5000 conflict
- environment variable override IMGTAGPLUS_PORT

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_

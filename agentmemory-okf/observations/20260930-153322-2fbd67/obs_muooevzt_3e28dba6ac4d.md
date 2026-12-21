---
type: file_edit
title: Updated CLI to print dynamic server port
description: Patch in imgtagplus/cli.py replaces hardcoded port 5000 with runtime port lookup.
resource: agentmemory://observation/obs_muooevzt_3e28dba6ac4d
tags: ["Python CLI", "dynamic server port", "status output", "web server", "file_edit"]
timestamp: 2026-09-30T22:27:53.846259+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

The CLI status output previously assumed the local web server always listened on port 5000. It now reports the actual port returned by _get_server_port(), improving accuracy when the server configuration differs.

## Facts
- Modified /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py.
- Changed the running server URL print from hardcoded http://127.0.0.1:5000 to an f-string using _get_server_port().
- The change is inside the if is_running block that prints web UI status.
- Patch succeeded and lint status was ok with no output.

## Concepts
- Python CLI
- dynamic server port
- status output
- web server

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_

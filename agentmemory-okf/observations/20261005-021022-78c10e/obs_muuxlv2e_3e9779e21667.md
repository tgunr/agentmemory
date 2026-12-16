---
type: file_edit
title: Update CLI to support configurable server port
description: Changing default port from 5000 to 5002 to avoid macOS AirPlay conflicts
resource: agentmemory://observation/obs_muuxlv2e_3e9779e21667
tags: ["port conflict", "environment variables", "daemon process", "macOS AirPlay Receiver", "file_edit"]
timestamp: 2026-10-05T07:31:52.835459+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The CLI was updated to move away from port 5000, which is often occupied on macOS. The changes introduce a configurable port mechanism using environment variables and ensure the CLI correctly reports and uses the dynamic port when starting the server daemon.

## Facts
- Default port changed from 5000 to 5002 because macOS AirPlay Receiver uses 5000.
- Added _get_server_port() to resolve port via IMGTAGPLUS_PORT env var or default.
- CLI now passes the resolved port to the server daemon via environment variables.
- .gitignore includes Python cache, .pytest_cache, and local model caches.

## Concepts
- port conflict
- environment variables
- daemon process
- macOS AirPlay Receiver

## Files
- `imgtagplus/cli.py`
- `.gitignore`

_Importance: 5 · Confidence: 1_

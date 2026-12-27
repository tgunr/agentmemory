---
type: FileRead
title: Read API.md sandbox and static route docs
description: docs/API.md lines 365-394 describe logging failures, sandbox constraints, and FastAPI routes
resource: agentmemory://observation/obs_mupv6lz3_527bd5c697e4
tags: ["API documentation", "sandbox behavior", "web server file access", "FastAPI docs route", "CLI headless path", "fileread"]
timestamp: 2026-10-01T18:25:11.098393+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 2
confidence: 1
---
# Summary

The document read focused on server behavior after the log endpoint section. It clarified that sandboxing affects only the web server, with default confinement to a sandbox root and opt-out via IMGTAGPLUS_FFSA=1, while CLI headless mode remains unconfined. It also documented static frontend routes and the generated FastAPI docs endpoint.

## Facts
- The read covered lines 365-394 of /Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md; the file has 395 total lines and was truncated at line 394.
- The preceding log endpoint returns a file response with the latest log attached and HTTP 404 with a simple HTML body when no matching logs exist.
- Sandboxing applies only to the web server flow, not the CLI headless path.
- By default, IMGTAGPLUS_FFSA unset or not equal to 1 confines file browsing to IMGTAGPLUS_SANDBOX_DIR or ./sandbox, and both browse and tagging requests are constrained to that root.
- Setting IMGTAGPLUS_FFSA=1 enables full file system access, makes the browse root the user's home directory, and bypasses path checks.
- The CLI headless path operates on whichever local input path the user passes and does not enforce the sandbox.
- / serves static/index.html, /static/* serves bundled frontend files, and /docs is FastAPI's generated interactive API reference for the same app.

## Concepts
- API documentation
- sandbox behavior
- web server file access
- FastAPI docs route
- CLI headless path

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md`

_Importance: 2 · Confidence: 1_

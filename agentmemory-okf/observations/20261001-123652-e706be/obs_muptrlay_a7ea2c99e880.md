---
type: FileRead
title: Read server.py backend implementation
description: Examining FastAPI routes and sandbox security logic
resource: agentmemory://observation/obs_muptrlay_a7ea2c99e880
tags: ["FastAPI", "Path sandboxing", "SSE (Server-Sent Events)", "Rate limiting", "XMP metadata", "fileread"]
timestamp: 2026-10-01T17:45:30.775270+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 6
confidence: 1
---
# Summary

The user read a portion of the FastAPI server implementation to understand the directory browsing and sandbox security model. This reveals how the application restricts file system access unless unrestricted browsing is explicitly enabled.

## Facts
- The server uses a sandbox mechanism controlled by the IMGTAGPLUS_FFSA environment variable.
- When FFSA_ENABLED is False, paths are restricted to SANDBOX_ROOT via _assert_sandbox and relative_to checks.
- The /api/browse endpoint lists directory contents and implements rate limiting.
- The /api/images endpoint (partially read) is designed for image listing.
- SSE (Server-Sent Events) is configured via SSEQueueHandler for logging.

## Concepts
- FastAPI
- Path sandboxing
- SSE (Server-Sent Events)
- Rate limiting
- XMP metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 6 · Confidence: 1_

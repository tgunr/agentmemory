---
type: FileRead
title: Read server.py lines 180-273 (FastAPI app setup)
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_mupth4b7_4c66249d5b04
tags: ["FastAPI", "SSE logging handler", "sandbox path traversal protection", "XMP sidecar tags", "API rate limiting", "fileread"]
timestamp: 2026-10-01T17:37:22.176706+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read a section of the FastAPI server.py file showing SSE logging setup, sandbox path protection logic, image record serialization, and the /api/browse directory listing endpoint. This reveals the core security model (FFSA sandbox toggle) and API surface for browsing images.

## Facts
- SSEQueueHandler added to imgtagplus logger at INFO level for streaming logs to frontend
- FFSA_ENABLED is true when IMGTAGPLUS_FFSA env var equals "1", enabling unrestricted browsing
- SANDBOX_ROOT defaults to server.py's parent/sandbox or IMGTAGPLUS_SANDBOX_DIR env var
- _assert_sandbox rejects paths outside sandbox unless FFSA_ENABLED, raising HTTP 403
- _serialize_image_record builds frontend image records including path, name, mtime, size, XMP tags, and sidecar existence
- /api/browse lists directories with rate limiting (100 req), sandbox enforcement, and ".." navigation
- /api/images endpoint begins at line 267 with path, recursive, and offset parameters

## Concepts
- FastAPI
- SSE logging handler
- sandbox path traversal protection
- XMP sidecar tags
- API rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_

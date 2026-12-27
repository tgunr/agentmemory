---
type: FileRead
title: Read API.md directory listing and tag endpoints
description: Documentation API reference, lines 140-199 of 395 (offset 140, limit 60)
resource: agentmemory://observation/obs_mupv6lz4_2719a9b52adf
tags: ["FastAPI HTTPException", "file picker directory listing", "sandboxing and path access control", "background thread tagging job", "CLIP model", "API documentation", "fileread"]
timestamp: 2026-10-01T18:25:11.100304+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 2
confidence: 1
---
# Summary

The documentation was read to understand the file-picker directory endpoint and the start of the tagging API. The endpoint handles directory navigation with sandbox or home-directory roots and returns only non-hidden directories, while errors use FastAPI-style detail messages. The read stopped mid-section, so the `POST /api/tag` request schema is only partially covered.

## Facts
- Read file /Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md; total 395 lines, 9812 bytes; content shown was lines 140-199 and truncated, with hint to use offset=200 to continue.
- Directory listing endpoint returns visible directories for the file picker; optional query parameter `path` accepts an absolute path, and with an empty path it starts at the sandbox root when sandboxing is enabled or the user's home directory with full file system access.
- Only directories are returned; hidden entries are omitted and files are not listed.
- Success response includes `current_path`, an `items` array of objects with `name`, `path`, and `is_dir`, and a `sandbox` boolean; example shows parent ".." and a "photos" directory.
- Errors use standard HTTP status codes: 404 for directory not existing, 403 for path outside sandbox or permission denied, and 429 for rate limit exceeded; error details are in the `detail` field using standard FastAPI HTTPException format.
- The browser cannot inspect local folders directly, so the frontend proxies navigation through this endpoint.
- The following section documents `POST /api/tag`, which starts a tagging job in a background thread with request fields including `input` (absolute path to an image or directory), `model_id` set to "clip", `threshold` 0.25, and `max_tags` 20.

## Concepts
- FastAPI HTTPException
- file picker directory listing
- sandboxing and path access control
- background thread tagging job
- CLIP model
- API documentation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md`

_Importance: 2 · Confidence: 1_

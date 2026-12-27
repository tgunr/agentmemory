---
type: FileRead
title: Read server.py lines 200-410: sandbox, browse, and image listing endpoints
description: imgtagplus FastAPI server security and directory browsing logic
resource: agentmemory://observation/obs_muq0d3gd_cacc4b179b31
tags: ["sandbox security model", "FastAPI file browser", "XMP metadata", "rate limiting", "pagination", "fileread"]
timestamp: 2026-10-01T20:50:11.769709+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Lines 200-410 of server.py reveal the sandbox security model and core browsing endpoints. Unrestricted mode (FFSA) is env-controlled; otherwise paths are confined to SANDBOX_ROOT. The browse endpoint lists directories with parent navigation, while list_images paginates gallery results. Image records include XMP tag metadata for the frontend viewer.

## Facts
- FFSA_ENABLED env var controls unrestricted browsing mode (IMGTAGPLUS_FFSA == "1")
- SANDBOX_ROOT defaults to ./sandbox, overridable via IMGTAGPLUS_SANDBOX_DIR
- _assert_sandbox rejects paths outside SANDBOX_ROOT unless FFSA_ENABLED
- /api/browse lists directories, defaults to Path.home() if FFSA_ENABLED else SANDBOX_ROOT
- /api/browse enforces sandbox containment when FFSA disabled
- /api/images requires path param, supports recursive/offset/limit pagination
- _serialize_image_record reads XMP tags, returns path/name/modified_at/size/tags/tag_count/xmp_exists
- Rate limiting applied per client IP at 100 requests
- Parent directory navigation shown unless at home/sandbox root or filesystem root

## Concepts
- sandbox security model
- FastAPI file browser
- XMP metadata
- rate limiting
- pagination

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_

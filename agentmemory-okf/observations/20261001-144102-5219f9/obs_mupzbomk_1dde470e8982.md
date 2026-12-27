---
type: FileRead
title: Read server.py lines 201-294 (image endpoints)
description: imgtagplus-fork FastAPI backend image browsing/serialization logic
resource: agentmemory://observation/obs_mupzbomk_1dde470e8982
tags: ["FastAPI endpoints", "directory browsing", "image gallery pagination", "XMP metadata", "fileread"]
timestamp: 2026-10-01T20:21:06.277204+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Continued reading imgtagplus server.py, covering image record serialization and the browse/list/get-image HTTP endpoints. These endpoints implement directory browsing with parent navigation and paginated image listing backed by a scan() helper.

## Facts
- _serialize_image_record returns path, name, modified_at (ISO with tz), size_bytes, tags, tag_count, xmp_exists
- browse_directory defaults current_path to Path.home() when path empty; validates existence/directory; returns ".." parent entry when not home or root; lists non-hidden entries sorted dirs-first case-insensitive; raises 403 on PermissionError
- browse response includes current_path, items, sandbox=False
- list_images requires path; clamps offset >=0 and limit 1..120 (default 60); calls scan(directory_path, recursive=recursive); paginates slice; returns current_path resolved, images serialized, total, offset, limit, has_more, recursive
- get_image_file starts at line 283, rate limit 200, requires path, validates Path(path) (truncated)

## Concepts
- FastAPI endpoints
- directory browsing
- image gallery pagination
- XMP metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_

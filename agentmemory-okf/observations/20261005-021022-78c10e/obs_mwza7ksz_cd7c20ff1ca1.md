---
type: Error
title: Memory add batch rejected: exceeds 4096 char limit
description: 3 imgtagplus entries could not be stored; 4030/4096 chars used, need 514 free
resource: agentmemory://observation/obs_mwza7ksz_cd7c20ff1ca1
tags: ["memory management", "imgtagplus", "APFS filesystem quirk", "OSError handling", "XMP sidecar", "error"]
timestamp: 2026-11-27T17:55:10.739912+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A memory tool call attempted to add three imgtagplus-related entries but was rejected because applying all three would exceed the 4096-character memory limit (4610 projected vs 4096). No operations were applied. The entries cover project location/server config, APFS Errno 11 read failures on Samples/, and the OSError fix in metadata.py. Stale entries must be removed or shortened before retrying.

## Facts
- imgtagplus project at /Users/davec/Desktop/DXF/imgtagplus; server binds 0.0.0.0:5002, health endpoint GET /health; IMGTAGPLUS_DEFAULT_DIR env var sets default browse directory
- Files under /Users/davec/Desktop/DXF/Samples/ intermittently fail with [Errno 11] Resource deadlock avoided on content reads — stat() succeeds but read() fails; APFS filesystem quirk on macOS
- imgtagplus/metadata.py:_read_existing_tags() must catch OSError (not just ET.ParseError) — GET /api/images returns 500 when XMP sidecars are unreadable due to filesystem locks; fix returns set() on OSError
- Memory usage at 4030/4096 chars; batch all-or-nothing; need removes or shortening of stale entries before retry

## Concepts
- memory management
- imgtagplus
- APFS filesystem quirk
- OSError handling
- XMP sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_

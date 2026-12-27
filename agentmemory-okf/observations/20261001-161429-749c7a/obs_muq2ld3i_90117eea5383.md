---
type: CommandRun
title: Inspect metadata sidecar functions and server imports
description: grep + sed in imgtagplus-fork
resource: agentmemory://observation/obs_muq2ld3i_90117eea5383
tags: ["sidecar metadata", "file hash", "FastAPI server", "commandrun"]
timestamp: 2026-10-01T21:52:36.748005+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Ran a grep to locate sidecar/hash/locking helpers in metadata.py and viewed the top of server.py. The metadata module exposes sidecar path, hash, read, and write helpers but no image-lock symbols, indicating locking is handled elsewhere (or absent). server.py depends on these metadata helpers.

## Facts
- metadata.py defines sidecar_path_for_image at line 88
- metadata.py defines tag_sidecar_path_for_image at line 182
- metadata.py defines compute_file_hash at line 193
- metadata.py defines read_tag_sidecar at line 202
- metadata.py defines write_tag_sidecar at line 224
- No _IMAGE_LOCKS or _get_image_lock symbols found in metadata.py
- server.py imports compute_file_hash (and others) from imgtagplus.metadata

## Concepts
- sidecar metadata
- file hash
- FastAPI server

## Files
- `imgtagplus/metadata.py`
- `imgtagplus/server.py`

_Importance: 3 · Confidence: 1_

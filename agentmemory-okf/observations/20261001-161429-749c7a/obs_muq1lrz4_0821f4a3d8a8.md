---
type: CommandRun
title: Search server.py for route and tag logic
description: Exploration of imgtagplus/server.py codebase
resource: agentmemory://observation/obs_muq1lrz4_0821f4a3d8a8
tags: ["XMP metadata extraction", "API route logic", "tagging system", "commandrun"]
timestamp: 2026-10-01T21:24:56.415153+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The command searched for route definitions and tag-related logic within the server implementation. This helps identify how image metadata is processed and how tag limits are enforced in the API.

## Facts
- imgtagplus/server.py uses read_xmp_tags and sidecar_path_for_image from imgtagplus.metadata
- Tag extraction occurs at line 199: tags = read_xmp_tags(image_path)
- Server implements a max_tags limit (default 20, max 200) at line 353
- Existing tests related to tags include test_server_tagging.py and test_tagger_cache.py

## Concepts
- XMP metadata extraction
- API route logic
- tagging system

## Files
- `imgtagplus/server.py`
- `tests/test_server_tagging.py`
- `tests/test_tagger_cache.py`

_Importance: 4 · Confidence: 1_

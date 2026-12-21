---
type: CommandRun
title: Located derived tag production and sidecar writing in imgtagplus
description: grep over imgtagplus/*.py for write_tag_sidecar, derived_tags, apply_feedback
resource: agentmemory://observation/obs_muqhswwz_c5215793f057
tags: ["derived tags", "write_tag_sidecar", "apply_feedback_at_scan", "XMP sidecar", "commandrun"]
timestamp: 2026-10-02T04:58:23.264688+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Searched the imgtagplus-fork codebase to find where derived tags are produced and written. Derived tags are merged in tags.py (apply_feedback_at_scan, never mutated in place), then persisted by write_tag_sidecar in metadata.py, orchestrated by server.py. The CLI tag worker lives in app.py's run() and writes XMP via write_xmp.

## Facts
- imgtagplus/metadata.py:257 defines write_tag_sidecar, which persists derived_tags into a sidecar file
- imgtagplus/metadata.py:287 stores derived_tags in the sidecar payload as dict(derived_tags) or existing default
- imgtagplus/server.py:34 imports write_tag_sidecar; lines 354-369 call it with derived_tags=sidecar.get("derived_tags"), initializing derived_tags to {} at line 354
- imgtagplus/tags.py:602 defines apply_feedback_at_scan; derived_tags are never mutated in place (line 610), merged via merge_tags
- imgtagplus/tags.py:420-440 shows derived_tags handling with DERIVED_CONFIDENCE_THRESHOLD suppression
- imgtagplus/app.py:112 defines the tag worker run(); imports write_xmp (line 26) and TAGS (line 30); _tag_with at line 35; write_xmp called at line 251

## Concepts
- derived tags
- write_tag_sidecar
- apply_feedback_at_scan
- XMP sidecar

## Files
- `imgtagplus/metadata.py`
- `imgtagplus/server.py`
- `imgtagplus/tags.py`
- `imgtagplus/app.py`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: grep app.py for XMP, sidecar, and rasterization references
description: Located tag-writing and vector-processing call sites in imgtagplus/app.py
resource: agentmemory://observation/obs_muqk23nq_38654e1d23ba
tags: ["XMP metadata", "sidecar files", "vector rasterization", "CLIP caching", "commandrun"]
timestamp: 2026-10-02T06:01:31.139357+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

The grep identified the relevant app.py locations for sidecar and XMP metadata writing, as well as vector rasterization during image processing. These references help trace the tagging workflow from source handling to metadata output.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork and searched imgtagplus/app.py for write_xmp, write_tag_sidecar, rasterize, .stem, sidecar_path_for_image, original, source_path, and orig.
- Matches included imports at lines 24 and 29-30.
- write_tag_sidecar is called around line 126.
- A CLIP caching comment appears around line 279.
- Vector drawing validation and rasterization occur around lines 315 and 322.
- write_xmp is called around line 352.

## Concepts
- XMP metadata
- sidecar files
- vector rasterization
- CLIP caching

## Files
- `imgtagplus/app.py`

_Importance: 4 · Confidence: 1_

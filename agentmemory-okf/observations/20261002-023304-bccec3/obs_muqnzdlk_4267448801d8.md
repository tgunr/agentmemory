---
type: Search
title: Searched for scan/refresh/apply/persist/write/read function definitions in imgtagplus
description: post_tool_call hook for search_files with pattern def (scan|refresh|apply|persist|write|read)
resource: agentmemory://observation/obs_muqnzdlk_4267448801d8
tags: ["Python function definition search", "metadata read/write layer", "XMP sidecar metadata", "search"]
timestamp: 2026-10-02T07:51:22.518053+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

A file search was run across the imgtagplus fork to locate functions matching metadata lifecycle operations (scan, refresh, apply, persist, write, read). The search returned 49 matches but was truncated, with visible matches in tui.py (refresh_status) and metadata.py (write_xmp, read_xmp_tags, read_tag_sidecar). This indicates the project has a substantial metadata read/write layer that warrants further exploration.

## Facts
- Project path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus
- Pattern matched 49 total functions (results truncated, lower bound)
- tui.py line 85: def refresh_status(self) -> None:
- metadata.py line 43: def write_xmp(image_path: Path, tags: Sequence[str], output_dir: Path | None = None)
- metadata.py line 95: def read_xmp_tags(image_path: Path, output_dir: Path | None = None) -> list[str]
- metadata.py line 235: def read_tag_sidecar(image_path: Path, output_dir: Path | None = None) -> dict[str, Any]
- Hint: use offset=30 to see more results or narrow pattern/file_glob

## Concepts
- Python function definition search
- metadata read/write layer
- XMP sidecar metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_

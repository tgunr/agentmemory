---
type: CommandRun
title: Viewed sidecar writer and image tagging loop in imgtagplus
description: Project: /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqjj711_a0f9a27ba0f2
tags: ["atomic file write (temp file + os.replace)", "JSON sidecar metadata", "vector rasterization before tagging", "read-modify-write merge strategy", "写入元数据侧边车文件", "commandrun"]
timestamp: 2026-10-02T05:46:49.042953+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

Inspected the image tagging pipeline and sidecar persistence logic in the imgtagplus-fork project. The processing loop in app.py handles both raster and vector images, rasterizing vectors to temp PNGs before tagging and writing sidecars against originals. The write_tag_sidecar function in metadata.py performs atomic, merge-aware writes of taxonomy JSON sidecars, preserving user-owned keys across updates.

## Facts
- imgtagplus/app.py lines 255-300 show the image processing loop that iterates over images, supports progress callbacks, handles vector extensions via rasterization to temp PNG, and tags non-vector files directly
- imgtagplus/metadata.py line 257 defines write_tag_sidecar(image_path, *, derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir, file_hash, merge=True) -> Path
- write_tag_sidecar creates/updates taxonomy JSON sidecar using read-modify-write when merge=True, preserving unknown keys while updating only taxonomy-owned keys
- Sidecar writes are atomic via temp file + os.replace to prevent truncation on crash mid-write
- Sidecar path is resolved by tag_sidecar_path_for_image(image_path, output_dir=output_dir), with parent directory created via mkdir(parents=True, exist_ok=True)
- Sidecar JSON includes schema_version=1, file_hash, filename, derived_tags, user_tags, user_deletions, and user_overrides
- Vector drawing workflow: validate + rasterize into isolated temp PNG, tag that, then write sidecar against the ORIGINAL vector file; can be skipped with --no-vector
- Vector errors (VectorFormatError, UnsupportedVectorError) trigger _prompt_on_error for continue/abort decision based on args.input_timeout, args.silent, args.continue_on_error

## Concepts
- atomic file write (temp file + os.replace)
- JSON sidecar metadata
- vector rasterization before tagging
- read-modify-write merge strategy
- 写入元数据侧边车文件

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_

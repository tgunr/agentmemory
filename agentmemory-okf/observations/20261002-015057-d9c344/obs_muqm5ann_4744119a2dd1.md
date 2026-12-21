---
type: Search
title: Search metadata_view.py for sidecar path usage
description: Grep for tag_sidecar_path_for_image calls with 40 lines of context
resource: agentmemory://observation/obs_muqm5ann_4744119a2dd1
tags: ["sidecar metadata", "taxonomy sidecar JSON", "SHA-256 file hashing", "graceful error handling", "image tagging pipeline", "search"]
timestamp: 2026-10-02T06:59:59.406173+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

A search_files grep in /tmp/metadata_view.py located the primary sidecar call site and surrounding definitions for the taxonomy sidecar helpers. The module defines a collision-free sidecar naming scheme (append .imgtagplus.json to the full filename), SHA-256 content hashing, and a fixed set of owned keys. The read path degrades gracefully to an empty dict on missing, corrupt, or non-object JSON, so a bad sidecar cannot crash a scan.

## Facts
- File searched: /tmp/metadata_view.py; pattern matched 113 total occurrences (results truncated, total_count_is_lower_bound true)
- _OWNED_SIDECAR_KEYS (lines 203-212): schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- tag_sidecar_path_for_image(image_path, output_dir=None) at line 215 returns base_dir / f"{image_path.name}{TAG_SIDECAR_SUFFIX}", where base_dir is output_dir if given else image_path.parent
- Sidecar naming avoids collisions between images differing only by extension: photo.png → photo.png.imgtagplus.json
- compute_file_hash(image_path) at line 226 returns SHA-256 hex digest, reading in 65536-byte chunks
- read_tag_sidecar(image_path, output_dir=None) at line 235 returns {} when the sidecar is missing or unreadable; logs a warning and returns {} on OSError or json.JSONDecodeError, and warns/ignores when JSON is not a dict
- Sidecar path construction call `sidecar = tag_sidecar_path_for_image(image_path, output_dir=output_dir)` appears at line 243 inside read_tag_sidecar

## Concepts
- sidecar metadata
- taxonomy sidecar JSON
- SHA-256 file hashing
- graceful error handling
- image tagging pipeline

## Files
- `/tmp/metadata_view.py`

_Importance: 3 · Confidence: 1_

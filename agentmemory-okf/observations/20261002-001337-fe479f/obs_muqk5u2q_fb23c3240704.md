---
type: discovery
title: Scanner, converter temp dirs, and sidecar signature locations
description: Codebase grep for extension handling, temp directories, and metadata sidecar API
resource: agentmemory://observation/obs_muqk5u2q_fb23c3240704
tags: ["image extensions", "temp directory", "sidecar metadata", "discovery"]
timestamp: 2026-10-02T06:04:25.344626+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Grepped the forked imgtagplus codebase to locate where vector extensions are registered, where temporary conversion directories are created, and the full signature of the sidecar writer. These are the key touchpoints for adding/removing vector format support and sidecar metadata writes.

## Facts
- imgtagplus/scanner.py defines IMAGE_EXTENSIONS including ".svg" and ".dxf" (lines 17-20)
- scanner.py validates input_path.suffix against IMAGE_EXTENSIONS (line 54) and filters files by IMAGE_EXTENSIONS (line 70)
- imgtagplus/converter.py uses tempfile.mkdtemp with prefix "imgtagplus-svg-" (line 190) and "imgtagplus-dxf-" (line 246)
- imgtagplus/metadata.py write_tag_sidecar signature accepts image_path, derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir, file_hash, merge (lines 257-268)
- write_tag_sidecar performs read-modify-write when merge=True (default)

## Concepts
- image extensions
- temp directory
- sidecar metadata

## Files
- `imgtagplus/scanner.py`
- `imgtagplus/converter.py`
- `imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Inspected XMP sidecar read/write functions in metadata.py
description: grep on imgtagplus/metadata.py for write_xmp and read_tag_sidecar definitions
resource: agentmemory://observation/obs_muqmnqog_0fab04b3677f
tags: ["XMP sidecar", "metadata read/write", "JSON sidecar files", "Python type hints", "graceful error handling", "commandrun"]
timestamp: 2026-10-02T07:14:19.980163+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

The developer searched imgtagplus/metadata.py for the XMP sidecar functions. Both write_xmp (line 43) and read_tag_sidecar (line 235) exist; write_xmp writes/merges XMP sidecars and read_tag_sidecar safely reads taxonomy sidecars with graceful fallback to an empty dict. The expected test file tests/test_metadata_sidecar.py is absent.

## Facts
- write_xmp defined at line 43 in imgtagplus/metadata.py; signature: write_xmp(image_path: Path, tags: Sequence[str], output_dir: Path | None = None, overwrite: bool = False) -> Path
- write_xmp writes or merges an XMP sidecar file for a source image
- read_tag_sidecar defined at line 235 in imgtagplus/metadata.py; signature: read_tag_sidecar(image_path: Path, output_dir: Path | None = None) -> dict[str, Any]
- read_tag_sidecar returns {} for missing/unreadable sidecars; corrupt JSON logs a warning and returns {} instead of crashing
- read_tag_sidecar uses tag_sidecar_path_for_image helper and json.loads with encoding="utf-8"
- tests/test_metadata_sidecar.py does not exist (grep failed: No such file or directory)

## Concepts
- XMP sidecar
- metadata read/write
- JSON sidecar files
- Python type hints
- graceful error handling

## Files
- `imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_

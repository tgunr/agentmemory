---
type: FileRead
title: Read metadata.py XMP sidecar writer
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_mupzac7j_16300a66140a
tags: ["XMP sidecar", "dc:subject keywords", "metadata merge", "fileread"]
timestamp: 2026-10-01T20:20:03.529269+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the metadata.py module implementing XMP sidecar generation and tag merging for ImgTagPlus. It exposes write_xmp, sidecar_path_for_image, and read_xmp_tags, with merge-on-write behavior by default.

## Facts
- Module generates Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject, recognized by Lightroom, Bridge, Darktable, digiKam, XnView.
- write_xmp(image_path, tags, output_dir=None, overwrite=False) writes or merges into an XMP sidecar; merges existing tags unless overwrite=True.
- sidecar_path_for_image returns output_dir/stem.xmp or image parent/stem.xmp.
- read_xmp_tags returns sorted tags from sidecar or [] when missing.
- Internal helpers: _build_xmp(tags, source_filename), _read_existing_tags.
- Namespaces registered: x, rdf, dc, xmp, xmpMM, lr.

## Concepts
- XMP sidecar
- dc:subject keywords
- metadata merge

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_

---
type: FileRead
title: Read ImgTagPlus XMP sidecar metadata module
description: metadata.py implements XMP .xmp writing/reading helpers for ImgTagPlus
resource: agentmemory://observation/obs_mupyb4j7_71381cf560ef
tags: ["XMP sidecar metadata", "dc:subject keywords", "Python ElementTree XML namespaces", "image tagging", "Lightroom and DAM compatibility", "fileread"]
timestamp: 2026-10-01T19:52:40.622762+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the ImgTagPlus metadata.py source to understand how image tags are persisted as Adobe-compatible XMP sidecars. The module centralizes .xmp creation, tag merging, and reading with graceful handling of missing sidecars. The file read was truncated inside _build_xmp, so the exact XML template beyond the function signature is not available.

## Facts
- metadata.py is an XMP sidecar writer for ImgTagPlus; it generates Adobe-compatible .xmp files storing keywords in dc:subject for Lightroom, Bridge, darktable, digiKam, XnView, and DAM systems.
- It defines XML namespaces x, rdf, dc, xmp, xmpMM, and lr and registers them with xml.etree.ElementTree to preserve prefixes.
- write_xmp(image_path, tags, output_dir=None, overwrite=False) at line 32 returns the .xmp Path; it defaults output_dir to image_path.parent, creates directories, names the sidecar from image stem plus .xmp, merges via sorted(existing_tags | set(tags)) when overwrite is false, and writes UTF-8 XML.
- sidecar_path_for_image(image_path, output_dir=None) at line 78 returns sidecar_dir / f"{image_path.stem}.xmp".
- read_xmp_tags(image_path, output_dir=None) at line 84 returns sorted tags and treats a missing sidecar as an empty list instead of raising an error.
- _build_xmp(tags, source_filename) at line 100 begins building the complete XMP XML string; the observation was truncated before its full implementation and _read_existing_tags implementation details.

## Concepts
- XMP sidecar metadata
- dc:subject keywords
- Python ElementTree XML namespaces
- image tagging
- Lightroom and DAM compatibility

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_

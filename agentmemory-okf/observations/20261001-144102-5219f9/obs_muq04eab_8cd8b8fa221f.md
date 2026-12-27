---
type: FileRead
title: Read XMP sidecar writer module metadata.py
description: Inspecting ImgTagPlus metadata.py for XMP sidecar generation and tag merge behavior
resource: agentmemory://observation/obs_muq04eab_8cd8b8fa221f
tags: ["XMP sidecar", "dc:subject", "ElementTree XML namespaces", "metadata merging", "ImgTagPlus", "fileread"]
timestamp: 2026-10-01T20:43:25.863755+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

The agent read metadata.py to understand how ImgTagPlus writes and merges XMP sidecar metadata for images. The module centralizes sidecar path derivation, tag merging, and XMP XML generation using ElementTree with predefined namespaces. This matters because behavior around merging versus overwriting and missing sidecars determines how tags are preserved across images.

## Facts
- metadata.py is described as an XMP sidecar file writer for ImgTagPlus, generating Adobe-compatible .xpm sidecar files that store keywords in the dc:subject field.
- The module uses xml.etree.ElementTree and registers namespaces including adobe:ns:meta/, RDF, dc, xmp, xmpMM, and Lightroom lr so ElementTree preserves prefixes.
- write_xmp(image_path, tags, output_dir=None, overwrite=False) writes or merges an XMP sidecar; default output directory is the image's parent and the filename is image stem plus .xmp.
- When overwrite is False and a sidecar exists, existing tags are read and merged with new tags, then sorted before writing; when overwrite is True, existing tags are replaced entirely.
- sidecar_path_for_image(image_path, output_dir=None) returns the .xmp path for an image, defaulting to the image's parent directory.
- read_xmp_tags(image_path, output_dir=None) returns sorted tags and treats a missing sidecar as an empty list rather than raising an error so untagged images can be rendered.
- The read output was truncated after the start of the _build_xmp helper, so the full XML template construction was not visible.

## Concepts
- XMP sidecar
- dc:subject
- ElementTree XML namespaces
- metadata merging
- ImgTagPlus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_

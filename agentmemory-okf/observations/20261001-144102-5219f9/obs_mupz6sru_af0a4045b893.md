---
type: CommandRun
title: Read metadata.py and server.py lines 196-305
description: imgtagplus-fork project, viewing XMP sidecar writer and server code
resource: agentmemory://observation/obs_mupz6sru_af0a4045b893
tags: ["XMP sidecar metadata", "dc:subject keywords", "XML namespace registration", "Python pathlib", "commandrun"]
timestamp: 2026-10-01T20:17:18.375399+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the imgtagplus/metadata.py XMP sidecar writer and attempted to view server.py lines 196-305. metadata.py provides write_xmp, sidecar_path_for_image, and read_xmp_tags functions for Adobe-compatible XMP metadata. The server.py output was truncated so its content is incomplete.

## Facts
- metadata.py is an XMP sidecar file writer that stores keywords in dc:subject, recognized by Lightroom, Bridge, Darktable, digiKam, XnView
- XML namespaces registered: x (adobe:ns:meta/), rdf, dc (purl.org/dc/elements/1.1/), xmp, xmpMM, lr (adobe:ns:lightroom/1.0/)
- write_xmp(image_path, tags, output_dir=None, overwrite=False) writes/merges tags into .xmp sidecar next to the image
- sidecar_path_for_image returns {stem}.xmp path in output_dir or image parent directory
- read_xmp_tags returns sorted tags from XMP sidecar, missing sidecars return empty list
- Default behavior merges existing tags with new ones unless overwrite=True
- Server.py lines 196-305 were requested via sed but output was truncated
- Project path: /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- XMP sidecar metadata
- dc:subject keywords
- XML namespace registration
- Python pathlib

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_

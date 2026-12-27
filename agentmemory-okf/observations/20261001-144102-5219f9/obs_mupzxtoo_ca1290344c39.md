---
type: CommandRun
title: Viewed metadata.py and app.py in imgtagplus-fork
description: Terminal command read XMP sidecar writer and app header
resource: agentmemory://observation/obs_mupzxtoo_ca1290344c39
tags: ["XMP sidecar files", "dc:subject keywords", "ElementTree namespace registration", "metadata writing", "commandrun"]
timestamp: 2026-10-01T20:38:19.252163+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

The agent inspected imgtagplus/metadata.py to understand the XMP sidecar writing logic, including namespace registration, tag merging, and file path resolution. The command also intended to view the first 130 lines of app.py, but the output was truncated before reaching that section. This matters because metadata.py is the core metadata persistence module for the ImgTagPlus fork.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork
- imgtagplus/metadata.py writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Registered XML namespaces: x, rdf, dc, xmp, xmpMM, lr via ET.register_namespace
- write_xmp(image_path, tags, output_dir=None, overwrite=False) merges existing tags by default, returns Path to written .xmp
- sidecar_path_for_image(image_path, output_dir=None) returns {stem}.xmp path
- read_xmp_tags(image_path, output_dir=None) returns sorted tags, missing sidecars return []
- Output truncated at line 93 of metadata.py; app.py content (=====APP-HEAD=====) was not visible

## Concepts
- XMP sidecar files
- dc:subject keywords
- ElementTree namespace registration
- metadata writing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_

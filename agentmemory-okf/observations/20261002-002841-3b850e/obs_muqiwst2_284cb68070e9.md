---
type: FileRead
title: Read ImgTagPlus XMP sidecar and taxonomy metadata module
description: metadata.py defines XMP keyword export and separate taxonomy JSON sidecar behavior.
resource: agentmemory://observation/obs_muqiwst2_284cb68070e9
tags: ["XMP sidecar files", "dc:subject keywords", "ElementTree namespace registration", "taxonomy JSON sidecar", "DAM metadata compatibility", "fileread"]
timestamp: 2026-10-02T05:29:24.177882+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 2
confidence: 1
---
# Summary

Read ImgTagPlus metadata.py to understand how image tags are persisted. The module exposes XMP sidecar writing for DAM compatibility while keeping analyzer taxonomy and user edit bookkeeping in a separate JSON sidecar. This separation matters because external DAM software should not receive internal analysis metadata.

## Facts
- metadata.py is the XMP sidecar writer for ImgTagPlus: it writes Adobe-compatible .xmp files storing keywords in dc:subject for DAM tools such as Lightroom, Bridge, darktable, digiKam, and XnView.
- It also owns the taxonomy JSON sidecar .imgtagplus.json, storing analyzer derived_tags plus user tags, deletions, overrides, and feedback_for_future_scans, deliberately separate from XMP so DAM software does not see internal bookkeeping.
- It defines namespaces x, rdf, dc, xmp, xmpMM, and lr and registers them with xml.etree.ElementTree so generated XMP preserves prefixes.
- write_xmp(image_path, tags, output_dir=None, overwrite=False) writes stem + .xmp, defaulting output_dir to the image parent and creating it; when the sidecar exists and overwrite is False it merges via _read_existing_tags using a sorted union, otherwise it replaces tags, and returns the .xmp path.
- sidecar_path_for_image returns stem + .xmp in output_dir or the image parent, and read_xmp_tags returns sorted tags while treating a missing sidecar as empty metadata rather than an error.

## Concepts
- XMP sidecar files
- dc:subject keywords
- ElementTree namespace registration
- taxonomy JSON sidecar
- DAM metadata compatibility

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 2 · Confidence: 1_

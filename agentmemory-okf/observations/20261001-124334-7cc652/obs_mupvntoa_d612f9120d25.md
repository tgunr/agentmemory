---
type: FileRead
title: Read ImgTagPlus XMP sidecar writer metadata.py
description: File read shows XMP keyword storage and merge behavior
resource: agentmemory://observation/obs_mupvntoa_d612f9120d25
tags: ["XMP sidecar", "dc:subject", "Adobe XMP", "Python xml.etree.ElementTree", "XML namespace registration", "metadata merge and read", "ImgTagPlus", "fileread"]
timestamp: 2026-10-01T18:38:34.229269+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

The agent read ImgTagPlus metadata.py, the XMP sidecar writer module. It confirms how keywords are stored in dc:subject, merged with existing sidecar tags, and read back safely with missing files handled as empty metadata. The read was truncated inside _build_xmp, so only the public API and merge behavior are fully confirmed.

## Facts
- metadata.py is an XMP sidecar writer for ImgTagPlus that generates Adobe-compatible .xmp files storing keywords in dc:subject for DAM systems such as Lightroom, Bridge, Darktable, digiKam, and XnView.
- The module imports logging, xml.etree.ElementTree, pathlib.Path, and typing.Sequence and registers namespaces x, rdf, dc, xmp, xmpMM, and lr so ElementTree preserves XML prefixes.
- write_xmp(image_path, tags, output_dir=None, overwrite=False) creates the output directory if needed, defaults to the image parent, writes output_dir/stem.xmp, merges existing tags unless overwrite is true, sorts merged tags, writes UTF-8, and returns the XMP path.
- sidecar_path_for_image(image_path, output_dir=None) returns the output directory or image parent joined with the image stem plus .xmp.
- read_xmp_tags(image_path, output_dir=None) returns sorted tags and treats a missing sidecar as an empty list instead of raising an error.
- Private helper _build_xmp(tags, source_filename) constructs a complete XMP XML string; the observed read output was truncated inside _build_xmp after the beginning of the XML declaration/xpacket, so the full template was not captured.

## Concepts
- XMP sidecar
- dc:subject
- Adobe XMP
- Python xml.etree.ElementTree
- XML namespace registration
- metadata merge and read
- ImgTagPlus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 2 · Confidence: 1_

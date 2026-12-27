---
type: FileRead
title: Read imgtagplus/metadata.py (first 60 lines)
description: XMP sidecar writer module, truncated at line 60 of 148
resource: agentmemory://observation/obs_muwdblz9_273e4b32f308
tags: ["XMP sidecar", "dc:subject keywords", "ElementTree namespaces", "fileread"]
timestamp: 2026-10-06T07:39:34.529003+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 3
confidence: 1
---
# Summary

Read the first 60 lines of the XMP sidecar writer module. It defines the namespace registry and the write_xmp function signature, but the core implementation (lines 61-148) was not shown due to truncation.

## Facts
- File: imgtagplus/metadata.py, 148 lines total, read partially (lines 1-60)
- Module writes Adobe-compatible XMP sidecar (.xmp) files storing keywords in dc:subject
- Recognised by Lightroom, Bridge, Darktable, digiKam, XnView and other DAM systems
- Imports: logging, xml.etree.ElementTree, pathlib.Path, typing.Sequence
- Namespace dict _NS defines prefixes x, rdf, dc, xmp, xmpMM, lr with Adobe/W3C URIs
- Namespaces registered via ET.register_namespace to preserve prefixes
- write_xmp(image_path, tags, output_dir=None, overwrite=False) -> Path
- output_dir defaults to image_path.parent and is created with mkdir(parents=True, exist_ok=True)
- overwrite controls whether existing tags are replaced or merged

## Concepts
- XMP sidecar
- dc:subject keywords
- ElementTree namespaces

## Files
- `imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_

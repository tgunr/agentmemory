---
type: FileRead
title: Inspect metadata.py XMP writer implementation
description: Viewed first 90 lines after locating write_xmp and read_xmp_tags
resource: agentmemory://observation/obs_muq38plr_d62df7856db7
tags: ["XMP sidecar", "metadata writer", "tag merge", "ElementTree namespaces", "fileread"]
timestamp: 2026-10-01T22:10:46.043609+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The command located the XMP metadata functions and displayed the module header plus write_xmp. It confirms that sidecar writing supports merge-by-default behavior and uses the declared Adobe XML namespaces.

## Facts
- grep found write_xmp at imgtagplus/metadata.py:42 and read_xmp_tags at imgtagplus/metadata.py:94
- metadata.py documents Adobe-compatible .xmp sidecars with dc:subject keywords and a separate .imgtagplus.json taxonomy sidecar
- Registered XML namespaces include x, rdf, dc, xmp, xmpMM, and lr
- write_xmp accepts image_path, tags, optional output_dir, and overwrite=False
- Unless overwrite is true, write_xmp merges existing tags from an existing sidecar before writing sorted tags
- write_xmp writes to output_dir or the image's parent directory and returns the .xmp path

## Concepts
- XMP sidecar
- metadata writer
- tag merge
- ElementTree namespaces

## Files
- `imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_

---
type: FileRead
title: Inspect imgtagplus image processing logic
description: Examining app.py and scanner.py for vector handling
resource: agentmemory://observation/obs_muqihe1j_90fedca4a64b
tags: ["vector rasterization", "sidecar XMP files", "image tagging workflow", "fileread"]
timestamp: 2026-10-02T05:17:25.203165+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The user inspected the core processing loop in app.py to understand how vector graphics are managed. The code shows that vectors are rasterized to PNGs before being passed to the tagger, with results saved as XMP sidecars.

## Facts
- imgtagplus/app.py contains logic to check if an image path is in VECTOR_EXTENSIONS.
- Vector files are handled via rasterize_vector() to create a temporary PNG for tagging.
- Vector tagging results are written as sidecar XMP files against the original vector file.
- The command also searched scanner.py for VECTOR definitions or scan methods.

## Concepts
- vector rasterization
- sidecar XMP files
- image tagging workflow

## Files
- `imgtagplus/app.py`
- `imgtagplus/scanner.py`

_Importance: 5 · Confidence: 1_

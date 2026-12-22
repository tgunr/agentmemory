---
type: file_edit
title: Add --no-use-png option to imgtagplus CLI
description: Patch in imgtagplus/cli.py adding a CLI flag for PNG usage
resource: agentmemory://observation/obs_muwdust8_b65d92ee85ba
tags: ["Python argparse", "CLI option", "store_false", "DXF SVG PDF image conversion", "file_edit"]
timestamp: 2026-10-06T07:54:29.849602+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A patch updated imgtagplus/cli.py to add a --no-use-png CLI flag that inverts the use_png setting. This lets users control whether files without a sibling PNG are skipped or rendered rather than converted.

## Facts
- Added argument --no-use-png with dest use_png and action store_false.
- The help text says it disables 'Use PNG' mode and that DXF/SVG/PDF files without an existing sibling PNG are skipped (tagging) or rendered on the fly (preview) instead of converted.
- The argument was inserted after the -r/--recursive argument and before -o/--output-dir in imgtagplus/cli.py; patch succeeded and lint status was ok.

## Concepts
- Python argparse
- CLI option
- store_false
- DXF SVG PDF image conversion

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_

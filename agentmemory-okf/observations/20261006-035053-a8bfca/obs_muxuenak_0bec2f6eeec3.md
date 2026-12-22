---
type: FileRead
title: Read lightbox tag management and rapid tagging code
description: sed extracted lines 680-780 of main.js
resource: agentmemory://observation/obs_muxuenak_0bec2f6eeec3
tags: ["lightbox tag management", "rapid tagging suite", "taxonomy axes", "keyboard hotkeys", "commitLightboxTags", "autocomplete", "fileread"]
timestamp: 2026-10-07T08:25:35.850814+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 3
confidence: 1
---
# Summary

The terminal command extracted lines 680-780 from the frontend main.js file, revealing lightbox tag CRUD logic (add, delete, navigate) and the start of the rapid tagging suite. This matters because it shows all taxonomy writes route through commitLightboxTags and keyboard hotkeys map directly to taxonomy axis keys.

## Facts
- Read lines 680-780 of /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js via sed
- Code includes delete tag handler with destructive styling and commitLightboxTags call
- addLightboxTag validates duplicates before appending a tag to the active image
- openLightboxAt sets activeIndex and opens the lightbox dialog; moveLightbox navigates adjacent images
- Rapid tagging suite defines AXIS_CHIP_CONTAINER_IDS for process/geometry/material/machine/output axes
- AXIS_HOTKEYS map keys p/g/m/c/o to taxonomy axes; taxonomyAxes fetched from /api/taxonomy
- Smart Autocomplete section begins at end of extracted range

## Concepts
- lightbox tag management
- rapid tagging suite
- taxonomy axes
- keyboard hotkeys
- commitLightboxTags
- autocomplete

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js`

_Importance: 3 · Confidence: 1_

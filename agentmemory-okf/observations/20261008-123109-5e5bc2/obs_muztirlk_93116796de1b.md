---
type: FileRead
title: Read lightbox tag management and autocomplete functions in main.js
description: Lines 700-800+ of imgtagplus/static/main.js
resource: agentmemory://observation/obs_muztirlk_93116796de1b
tags: ["lightbox tag management", "smart autocomplete", "taxonomy axes", "XMP sidecar", "fileread"]
timestamp: 2026-10-08T17:36:20.788986+00:00
source: agentmemory
session_id: 20261008_123109_5e5bc2
importance: 3
confidence: 1
---
# Summary

Read a section of main.js containing lightbox tag submission, open/move navigation, and the rapid tagging suite including smart autocomplete and taxonomy axis chips. The code shows how image tags are validated, committed via commitLightboxTags, and how autocomplete excludes existing tags or batch records. Taxonomy axes are driven by /api/taxonomy and writes integrate with /api/tags/user plus XMP sidecar metadata for DAM tool visibility.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js
- Function at line 720 opens lightbox at a given image index and resets tag input/error state
- Function at line 739 moves lightbox navigation by step with bounds checking
- Rapid tagging suite defines five taxonomy axis chip containers: process, geometry_kind, material_family, machine_context, output_intent
- Axis hotkeys mapped: p=process, g=geometry_kind, m=material_family, c=machine_context, o=output_intent
- Smart autocomplete buildAutocomplete supports batch exclusion and current-image tag exclusion
- Taxonomy data fetched from /api/taxonomy; tag writes go through /api/tags/user with XMP sidecar keyword union

## Concepts
- lightbox tag management
- smart autocomplete
- taxonomy axes
- XMP sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js`

_Importance: 3 · Confidence: 1_

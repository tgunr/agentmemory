---
type: file_edit
title: Add Use PNG for DXF/SVG/PDF toggle to viewer
description: imgtagplus static viewer settings panel
resource: agentmemory://observation/obs_muwdrz9a_dc897f62a53a
tags: ["HTML viewer settings UI", "checkbox toggle", "DXF SVG PDF PNG conversion", "file preview and tagging", "file_edit"]
timestamp: 2026-10-06T07:52:18.235659+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

The viewer settings panel gained a PNG conversion toggle for vector formats, allowing users to enable or disable prerendered PNG generation for DXF/SVG/PDF preview and tagging. This small UI change adds a user-visible setting but does not itself implement the backend conversion behavior described in its tooltip.

## Facts
- Added a checkbox labeled "Use PNG for DXF/SVG/PDF" with id viewer-use-png, role switch, class input, and checked default.
- The label title states DXF/SVG/PDF files convert to a PNG next to the original for preview and tagging; when off, vector files preview via on-the-fly rendering and are never written.
- New control was inserted after the Include subdirectories recursively checkbox and before the viewer-summary paragraph in imgtagplus/static/index.html.
- Patch reported success; lint was skipped because no linter exists for .html files.

## Concepts
- HTML viewer settings UI
- checkbox toggle
- DXF SVG PDF PNG conversion
- file preview and tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/index.html`

_Importance: 4 · Confidence: 1_

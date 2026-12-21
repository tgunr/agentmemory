---
type: file_edit
title: Add Use PNG toggle for DXF/SVG/PDF to scan options
description: Index HTML gains a checked toggle beside recursive scan setting
resource: agentmemory://observation/obs_muwdroh5_dffffdc480b8
tags: ["HTML checkbox switch", "DXF SVG PDF PNG conversion", "image tagging UI", "file_edit"]
timestamp: 2026-10-06T07:52:04.262353+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A UI toggle was added to the scan options in the index HTML to control PNG conversion for DXF/SVG/PDF inputs. The checkbox is checked by default and documents both tagging/preview behavior and the off-state behavior for vector files.

## Facts
- Patched /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/index.html successfully.
- Inserted a label and checked checkbox with id use-png, role switch, and class input after the existing recursive scan checkbox.
- The new label reads Use PNG for DXF/SVG/PDF and includes a tooltip explaining that DXF/SVG/PDF files convert to PNG next to the original for tagging and preview.
- The tooltip states that when the option is off, vector files are never written and preview renders on the fly.
- The patch appears around line 141 in the existing options row and leaves the recursive scan checkbox intact.
- Lint was skipped because no linter is configured for HTML files.
- Tool warned the file was last read with offset/limit pagination, so remaining pages should be read or patch used before overwriting.

## Concepts
- HTML checkbox switch
- DXF SVG PDF PNG conversion
- image tagging UI

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/index.html`

_Importance: 5 · Confidence: 1_

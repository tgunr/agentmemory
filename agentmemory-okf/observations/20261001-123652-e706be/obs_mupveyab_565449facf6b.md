---
type: FileRead
title: SPEC.md lines 36-53: viewer behavior and zero-images handling
description: Reading specification sections on viewer mode and empty-result behavior
resource: agentmemory://observation/obs_mupveyab_565449facf6b
tags: ["XMP sidecar", "viewer mode", "lightbox navigation", "empty-result handling", "fileread"]
timestamp: 2026-10-01T18:31:40.304897+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the middle section of SPEC.md covering malformed-XMP handling, viewer-mode behavior, and zero-images behavior. These define the web UI viewer (grid/list, sidecar XMP tags, lightbox keyboard navigation) and the empty-result contract (exit 0 with progress callback (0,0,"") plus a WARNING log).

## Facts
- Malformed existing XMP is treated as unreadable input, ignored with a warning rather than crashing the run
- XML-special characters in tags must be escaped correctly
- Web UI includes a viewer mode for browsing a selected directory of images
- Viewer browsing reuses the existing sandbox-aware directory picker
- Viewer lists supported image files and can optionally include subdirectories recursively
- Viewer supports both grid and list preview modes
- Viewer reads tags from .xmp sidecar files next to each image
- Images without sidecar tags still appear with an explicit empty-tag state
- Lightbox supports previous/next navigation and keyboard shortcuts ArrowLeft, ArrowRight, Escape
- Lightbox keeps a consistent preview frame size while navigating
- When scanner finds no supported images, app.run() returns exit code 0 but fires progress callback with (0, 0, "")
- Web server emits WARNING log: "No images found at {path}."

## Concepts
- XMP sidecar
- viewer mode
- lightbox navigation
- empty-result handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md`

_Importance: 5 · Confidence: 1_

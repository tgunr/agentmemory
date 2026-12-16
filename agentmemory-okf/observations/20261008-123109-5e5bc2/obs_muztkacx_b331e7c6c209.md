---
type: CommandRun
title: Inspect UI components and documentation for filtering/viewing
description: Searching tui.py, README.md, and SPEC.md for search and viewer logic
resource: agentmemory://observation/obs_muztkacx_b331e7c6c209
tags: ["TUI widgets", "lightbox viewer", "XMP tags", "image delivery API", "commandrun"]
timestamp: 2026-10-08T17:37:31.759260+00:00
source: agentmemory
session_id: 20261008_123109_5e5bc2
importance: 3
confidence: 1
---
# Summary

The user is investigating the implementation of search/input widgets in the TUI and checking documentation for lightbox and viewer functionality. This helps identify how user input is handled and how images are displayed.

## Facts
- tui.py contains Input widgets for path, directory, threshold, and max-tags at lines 226, 232, 241, and 244.
- README.md mentions an "Image viewer lightbox" and an API endpoint `GET /api/image` for lightbox delivery.
- The application includes built-in grid/list views and a lightbox viewer for inspecting XMP tags.

## Concepts
- TUI widgets
- lightbox viewer
- XMP tags
- image delivery API

## Files
- `imgtagplus/tui.py`
- `README.md`
- `SPEC.md`

_Importance: 3 · Confidence: 1_

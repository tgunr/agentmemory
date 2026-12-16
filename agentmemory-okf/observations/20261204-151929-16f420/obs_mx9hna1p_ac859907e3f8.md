---
type: discovery
title: Analyze render_panels.py logic
description: Remote code inspection via SSH to understand thumbnail and manifest generation
resource: agentmemory://observation/obs_mx9hna1p_ac859907e3f8
tags: ["incremental rendering", "macOS Finder tags", "extended attributes (xattr)", "JSON manifest", "atomic file writes", "discovery"]
timestamp: 2026-12-04T21:21:02.365373+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 5
confidence: 1
---
# Summary

I executed a remote Python snippet via SSH to grep the source code of `render_panels.py` for key keywords. This revealed the core logic for how the panel rendering system handles file discovery, metadata-based exclusion, and manifest generation.

## Facts
- The script `/opt/panelrender/render_panels.py` walks `/beta/design/Laser/Panels/Categories` to render thumbnails.
- It uses macOS Finder tags (via `os.getxattr` and `TAG = "user.DosStream.com.apple.metadata:_kMDItemUserTags:$DATA"`) to implement an exclusion mechanism.
- Files with "exclude" or "gray" tags are skipped.
- It maintains a `.render-state.json` for incremental rendering and produces a `manifest.json`.
- Output locations: `CACHE/manifest.json` and `CACHE/thumbs/`.

## Concepts
- incremental rendering
- macOS Finder tags
- extended attributes (xattr)
- JSON manifest
- atomic file writes

## Files
- `/opt/panelrender/render_panels.py`

_Importance: 5 · Confidence: 1_

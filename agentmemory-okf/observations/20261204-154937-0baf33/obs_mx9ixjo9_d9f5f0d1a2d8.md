---
type: file_write
title: Staged Red review integration documentation
description: Finder tag-based review system for panel gallery rendering
resource: agentmemory://observation/obs_mx9ixjo9_d9f5f0d1a2d8
tags: ["Finder tags", "xattrs", "SHA-256 hash verification", "Atomic file replacement", "Gallery manifest", "Samba-style binary-plist xattrs", "SVG rendering", "file_write"]
timestamp: 2026-12-04T21:57:01.017367+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 5
confidence: 1
---
# Summary

The output documents a staged Red review integration where Finder-tagged SVG items receive review badges in a gallery manifest. A private writer maintains cut-review.json with SHA-256-verified statuses and reason codes via atomic replace, while the renderer independently derives badges from actual Red Finder tags. The system emphasizes atomic writes, private data non-disclosure, stale hash rejection, malformed xattr preflight abort, and comprehensive test coverage including symlink escape prevention.

## Facts
- renderer-tagged.py reads Finder tags but never writes tags or source files
- /opt/panelrender/cut-review.json maps category-relative POSIX source paths to objects containing source_hash (SHA-256 hex), status (review/risky/unverifiable), and reasons
- Recognized reason codes: open_contours, self_intersections, duplicate_geometry, unsupported_entities, invalid_geometry, small_features, disconnected_parts, unverifiable, manual_review
- Tagged items get review: {"tagged": true} in public manifest; fixed safe reason added only when accepted status, SHA-256, and at least one recognized reason match
- Gallery renders warning in grid and lightbox, exposes in accessible name/description, escapes output, works with old manifests lacking review
- test_tagged.py runs against isolated /tmp trees with real Samba-style binary-plist-with-NUL xattrs, real rsvg-convert renderer, and PHP CLI; DXF and raster rendering not exercised

## Concepts
- Finder tags
- xattrs
- SHA-256 hash verification
- Atomic file replacement
- Gallery manifest
- Samba-style binary-plist xattrs
- SVG rendering

## Files
- `/opt/panelrender/cut-review.json`
- `renderer-tagged.py`
- `test_tagged.py`
- `gallery-tagged.php`

_Importance: 5 · Confidence: 1_

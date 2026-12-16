---
type: discovery
title: Reveal-in-Finder Utility Architecture Handoff
description: Technical specification for cross-platform path resolution and Finder opening
resource: agentmemory://observation/obs_mxoobt6a_fecac57f1b02
tags: ["cross-platform path resolution", "local helper server", "browser-to-os bridge", "path mapping", "discovery"]
timestamp: 2026-12-15T12:24:37.234123+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 7
confidence: 1
---
# Summary

Documented the handoff for the Reveal-in-Finder utility, detailing the bridge between the browser-based admin interface and the local Mac filesystem. It establishes the contract for path resolution and the specific layers required to bypass browser limitations when interacting with Finder.

## Facts
- Utility uses a three-layer architecture: Browser JS (admin popup) -> Python Helper (local Mac server) -> Finder (open -R).
- Python helper runs a local server on http://127.0.0.1:8765/reveal.
- Linux server (carltoncrafted.com) uses designs-paths.php for path resolution only, without spawning Finder.
- Canonical designs root is /beta/design/Laser/Panels/Categories (or mapped /Volumes/design/ on Mac).
- Contract supports multiple item shapes: strings, selection records, or objects with path/category/file keys.
- Status codes include: ok, missing, invalid, no_path, unsupported_platform, error.

## Concepts
- cross-platform path resolution
- local helper server
- browser-to-os bridge
- path mapping

## Files
- `admin/reveal-in-finder.js`
- `reveal_in_finder.py`
- `admin/designs-paths.php`
- `designs/index.php`
- `admin-lib.php`

_Importance: 7 · Confidence: 1_

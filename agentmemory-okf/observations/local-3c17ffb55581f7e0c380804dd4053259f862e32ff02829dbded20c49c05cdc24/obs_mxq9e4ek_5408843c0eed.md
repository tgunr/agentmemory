---
type: Search
title: Search for macOS Finder reveal integration
description: Searching codebase for reveal, Finder, and NSWorkspace patterns
resource: agentmemory://observation/obs_mxq9e4ek_5408843c0eed
tags: ["macOS Finder integration", "local loopback helper", "JavaScript contract", "cross-platform compatibility", "search"]
timestamp: 2026-12-16T15:02:03.212296+00:00
source: agentmemory
session_id: local-3c17ffb55581f7e0c380804dd4053259f862e32ff02829dbded20c49c05cdc24
importance: 6
confidence: 1
---
# Summary

Searched for terms related to revealing files in Finder to understand the architecture of the macOS-specific administrative features. Discovered a client-server bridge using a Python script and a local loopback server to allow the web interface to interact with the macOS filesystem.

## Facts
- The system uses a Mac-side helper (reveal_in_finder.py) to bridge web admin actions to the macOS Finder.
- Integration relies on a JavaScript contract (window.CcRevealInFinder) and a loopback endpoint (http://127.0.0.1:8765/reveal).
- The reveal functionality is macOS-only and is explicitly checked via PHP_OS_FAMILY.
- Found related files: admin/designs-paths.php, admin/edit-bar.js, admin/actions-popup.js, and reveal-in-finder.js.

## Concepts
- macOS Finder integration
- local loopback helper
- JavaScript contract
- cross-platform compatibility

## Files
- `/Volumes/alpha/sites/cc/admin/designs-paths.php`
- `/Volumes/alpha/sites/cc/admin/edit-bar.js`
- `/Volumes/alpha/sites/cc/admin/actions-popup.js`
- `/Volumes/alpha/sites/cc/auth/auth-lib.php`

_Importance: 6 · Confidence: 1_

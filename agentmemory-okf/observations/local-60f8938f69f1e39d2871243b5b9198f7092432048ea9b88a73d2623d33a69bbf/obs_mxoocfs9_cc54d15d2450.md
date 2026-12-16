---
type: discovery
title: Reveal-in-Finder utility deployment and architecture
description: Implementation of a cross-platform bridge between web admin and macOS Finder
resource: agentmemory://observation/obs_mxoocfs9_cc54d15d2450
tags: ["cross-platform bridge", "path resolution", "loopback helper", "server-to-local path mapping", "directory traversal protection", "discovery"]
timestamp: 2026-12-15T12:25:06.537551+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 8
confidence: 1
---
# Summary

The developer successfully implemented and deployed a system to reveal web-managed design files in the macOS Finder. The system bridges the web server and local Mac hardware through a combination of PHP path resolution, a Python loopback helper, and a JS frontend component.

## Facts
- Three-layer architecture: PHP server-side resolver, Python Mac utility/helper, and JS frontend bridge.
- PHP layer uses designs-paths.php as single source of truth for cc_designs_root.
- Python utility (reveal-in-finder.py) handles path resolution, loopback helper, and Finder interaction via Electron shell.showItemInFolder.
- JS bridge uses CcRevealInFinder.reveal() to trigger the popup for the first selected item.
- Path mapping translates server-absolute paths (/beta/design/...) to Mac mount paths (/Volumes/design/...).
- Security: Validates containment under root; rejects traversal/outside/malformed paths.
- Testing: Python 30/30 OK, PHP 27/27 OK.

## Concepts
- cross-platform bridge
- path resolution
- loopback helper
- server-to-local path mapping
- directory traversal protection

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/reveal_in_finder.py`
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/reveal-in-finder.js`
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/designs-paths.php`
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/README-reveal-in-finder.md`
- `/alpha/sites/cc/admin/designs-paths.php`
- `/alpha/sites/cc/admin/reveal-in-finder.js`
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/designs/index.php`

_Importance: 8 · Confidence: 1_

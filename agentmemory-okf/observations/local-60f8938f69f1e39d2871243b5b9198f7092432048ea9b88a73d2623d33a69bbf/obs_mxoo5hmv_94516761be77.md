---
type: FileRead
title: Read reveal-in-finder utility script
description: Python utility for macOS Finder integration
resource: agentmemory://observation/obs_mxoo5hmv_94516761be77
tags: ["path resolution", "macOS Finder integration", "Samba mount mapping", "CLI utility", "environment variable configuration", "fileread"]
timestamp: 2026-12-15T12:19:42.343420+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The agent read a Python utility designed to map server-side design paths to local macOS Samba mounts and reveal them in Finder. This is a core component for the admin interface to allow users to quickly access design files locally.

## Facts
- The script resolves design file paths for the carltoncrafted.com admin "actions popup".
- Server root is /beta/design/Laser/Panels/Categories.
- macOS Samba mount root is /Volumes/design/Laser/Panels/Categories.
- Supports overriding root via CC_DESIGNS_ROOT environment variable.
- Accepts various input shapes: JSON objects (id, category/subdir/file, relPath, path) or plain strings (pipe-separated or slash-separated).
- Uses 'open -R' to reveal items in macOS Finder.

## Concepts
- path resolution
- macOS Finder integration
- Samba mount mapping
- CLI utility
- environment variable configuration

## Files
- `reveal-in-finder`

_Importance: 5 · Confidence: 1_

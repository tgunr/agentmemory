---
type: FileRead
title: Read reveal-in-finder utility
description: Examining macOS Finder utility script
resource: agentmemory://observation/obs_mxq9m41a_96b73fa3ead0
tags: ["path mapping", "Samba mount", "macOS Finder", "environment variable override", "CLI utility", "fileread"]
timestamp: 2026-12-16T15:08:15.982402+00:00
source: agentmemory
session_id: local-3c17ffb55581f7e0c380804dd4053259f862e32ff02829dbded20c49c05cdc24
importance: 3
confidence: 1
---
# Summary

The user read the source code of a local Python utility designed to reveal design files in macOS Finder. This script handles the translation between server-side file paths and local Samba mount points.

## Facts
- The script is a Python utility located at /Users/davec/.local/bin/reveal-in-finder
- It maps server paths (/beta/design/...) to Mac Samba mount paths (/Volumes/design/...)
- The canonical server root is /beta/design/Laser/Panels/Categories
- It supports multiple input formats including JSON shapes, IDs, and relative/absolute paths
- Environment variable CC_DESIGNS_ROOT can override the designs root

## Concepts
- path mapping
- Samba mount
- macOS Finder
- environment variable override
- CLI utility

## Files
- `/Users/davec/.local/bin/reveal-in-finder`

_Importance: 3 · Confidence: 1_

---
type: file_edit
title: Update DXF discovery method in skill documentation
description: Refining technical advice for locating DXF vector files
resource: agentmemory://observation/obs_mul8pb22_b6c95382ebb6
tags: ["macOS Spotlight", "mdfind", "file discovery performance", "network-mounted volumes", "file_edit"]
timestamp: 2026-09-28T12:44:47.543422+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 3
confidence: 0.9
---
# Summary

The skill documentation for 'dxf-vector-files' was patched to provide more accurate performance warnings. It clarifies that while Spotlight is efficient, recursive directory walks via `find` can cause timeouts on network volumes.

## Facts
- Updated documentation to replace the generic `find` command with a specific mention of its slow performance on network-mounted volumes.
- Emphasized the use of `mdfind -name .dxf` (Spotlight) for faster discovery across home tree and iCloud Drive.

## Concepts
- macOS Spotlight
- mdfind
- file discovery performance
- network-mounted volumes

## Files
- `dxf-vector-files`

_Importance: 3 · Confidence: 0.9_

---
type: FileRead
title: Read SPEC.md execution modes and input behavior
description: Lines 7-20 of 82 in project specification
resource: agentmemory://observation/obs_mupvew3j_68f7f4df856f
tags: ["CLI", "web UI", "sandbox", "image processing", "fileread"]
timestamp: 2026-10-01T18:31:37.465605+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

This read captured the specification's supported execution modes and input behavior sections. It documents CLI and web UI usage, sandbox restrictions, supported image types, path handling, and recursive directory scanning.

## Facts
- Read /Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md lines 7-20 of 82.
- Supported execution modes are headless CLI against a file or directory and local web UI on 127.0.0.1:5000.
- The web UI defaults to sandboxed browsing unless full file system access is explicitly enabled.
- Supported image extensions are .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, and .gif.
- A single image path processes one file; a directory path scans one level or recursively depending on --recursive.
- Missing paths are rejected before processing starts.
- In sandbox mode, server-side browse and tag requests must stay within the configured sandbox root.

## Concepts
- CLI
- web UI
- sandbox
- image processing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md`

_Importance: 3 · Confidence: 1_

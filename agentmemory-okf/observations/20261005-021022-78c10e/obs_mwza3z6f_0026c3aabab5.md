---
type: CommandRun
title: Python diagnostic scans images and reads XMP tags
description: Ran inline python in /Users/davec/Desktop/DXF/imgtagplus to test imgtagplus on sample images
resource: agentmemory://observation/obs_mwza3z6f_0026c3aabab5
tags: ["XMP metadata reading", "resource deadlock", "image file scanning", "OSError Errno 11", "commandrun"]
timestamp: 2026-11-27T17:52:22.743538+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

An inline Python command scanned 15 images in /Users/davec/Desktop/DXF/Samples using imgtagplus.scanner.scan, then attempted to read XMP tags on the first three. All three reads failed with OSError [Errno 11] Resource deadlock avoided, indicating a resource contention or file-locking issue when accessing metadata. The command completed with exit code 0 despite per-file errors.

## Facts
- Tool: terminal, command: .venv/bin/python -c "...", exit_code: 0, duration_ms: 316
- Scanned directory: /Users/davec/Desktop/DXF/Samples (recursive=False)
- Found 15 images total
- Reading XMP tags on first 3 images raised OSError [Errno 11] Resource deadlock avoided
- Affected files: 10_preview.png, 111.dxf, 13_preview.png
- Command was auto-approved via saved 'always' approval for script execution via -c flag

## Concepts
- XMP metadata reading
- resource deadlock
- image file scanning
- OSError Errno 11

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`
- `/Users/davec/Desktop/DXF/Samples`

_Importance: 4 · Confidence: 1_

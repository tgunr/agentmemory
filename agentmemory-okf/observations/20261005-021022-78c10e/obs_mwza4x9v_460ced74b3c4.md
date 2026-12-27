---
type: CommandRun
title: XMP tag reads fail with Resource deadlock avoided
description: Terminal python script scanned 15 images and failed to read XMP sidecar files
resource: agentmemory://observation/obs_mwza4x9v_460ced74b3c4
tags: ["XMP metadata", "resource deadlock", "imgtagplus", "Errno 11", "commandrun"]
timestamp: 2026-11-27T17:53:06.931485+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

A Python script using imgtagplus scanned 15 images in /Users/davec/Desktop/DXF/Samples and attempted to read XMP sidecar tags, but every XMP read failed with [Errno 11] Resource deadlock avoided. Tags returned as empty lists and the process exited with code 0. The terminal command was auto-approved under a previously saved 'always' approval for -c script execution.

## Facts
- Ran .venv/bin/python -c script in /Users/davec/Desktop/DXF/imgtagplus
- Scanned /Users/davec/Desktop/DXF/Samples non-recursively, found 15 images
- read_xmp_tags failed with [Errno 11] Resource deadlock avoided for multiple .xmp files (10_preview.png, 111.dxf, 13_preview.png, 14_preview.png, 2_preview.png)
- All sampled images returned empty tags=[] despite read errors
- Exit code 0, command auto-approved via saved 'always' approval for script execution via -c flag

## Concepts
- XMP metadata
- resource deadlock
- imgtagplus
- Errno 11

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`
- `/Users/davec/Desktop/DXF/Samples`

_Importance: 3 · Confidence: 1_

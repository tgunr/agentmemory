---
type: file_write
title: DXF fixture copy script written
description: Helper script to copy test DXF fixtures between projects
resource: agentmemory://observation/obs_mupx85hd_3f47d0a74c19
tags: ["test fixtures", "file copying", "DXF files", "file_write"]
timestamp: 2026-10-01T19:22:22.269436+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 3
confidence: 1
---
# Summary

A Python helper script was created to copy two DXF fixture files from an image-classifier project's samples directory into an imgtagplus-fork project's tests/fixtures directory. This supports test data setup by moving sample DXF files into the fork's test fixture tree.

## Facts
- Script written to /tmp/hermes-copy-dxf-fixtures.py (480 bytes)
- Resolved path: /private/tmp/hermes-copy-dxf-fixtures.py
- Copies "13.dxf" and "2-line.dxf" from /Users/davec/Desktop/DXF/image-classifier/public/samples to /Users/davec/Desktop/DXF/imgtagplus-fork/tests/fixtures
- Destination directory created with exist_ok=True; files read/written in binary mode

## Concepts
- test fixtures
- file copying
- DXF files

## Files
- `/tmp/hermes-copy-dxf-fixtures.py`

_Importance: 3 · Confidence: 1_

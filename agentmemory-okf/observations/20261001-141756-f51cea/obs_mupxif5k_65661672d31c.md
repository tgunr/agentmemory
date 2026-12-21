---
type: file_write
title: Sanity check script for DXF scan and rasterize written
description: /tmp/hermes-sanity-check.py created with converter and scanner tests
resource: agentmemory://observation/obs_mupxif5k_65661672d31c
tags: ["DXF scanning", "vector rasterization", "temporary file cleanup", "context manager", "imgtagplus", "file_write"]
timestamp: 2026-10-01T19:30:21.366143+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 3
confidence: 1
---
# Summary

A Python sanity check script was written to verify the DXF scanner discovers fixture files, the vector converter rasterizes DXF files, and temporary directories are cleaned up both via explicit close() and context manager exit. The file was created, directories were made, content was verified, and linting passed with no issues.

## Facts
- Script scans tests/fixtures using imgtagplus.scanner.scan and prints found DXF file names
- Rasterizes generated-part.dxf via converter.rasterize_vector, prints path, format, size, and verifies tmpdir cleanup after r.close()
- Uses context manager for 2-lines.dxf rasterization and verifies rh._tmpdir does not exist after exit
- 664 bytes written, lint status ok, resolved path /private/tmp/hermes-sanity-check.py

## Concepts
- DXF scanning
- vector rasterization
- temporary file cleanup
- context manager
- imgtagplus

## Files
- `/tmp/hermes-sanity-check.py`

_Importance: 3 · Confidence: 1_

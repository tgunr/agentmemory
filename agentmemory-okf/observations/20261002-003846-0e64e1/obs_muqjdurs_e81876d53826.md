---
type: FileRead
title: Read ImgTagPlus app.py processing loop
description: Lines 273-358 of image tagging application
resource: agentmemory://observation/obs_muqjdurs_e81876d53826
tags: ["image processing", "XMP metadata sidecar", "vector rasterization", "batch CLI processing", "fileread"]
timestamp: 2026-10-02T05:42:39.878360+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 3
confidence: 1
---
# Summary

The agent read lines 273-358 of app.py, revealing the main image processing loop that handles vector rasterization, XMP sidecar generation, error handling with interactive continuation prompts, and final run summary reporting with runtime statistics.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Vector files are validated and rasterized into isolated temporary PNGs before tagging
- The --no-vector flag skips vector processing entirely
- VectorFormatError and UnsupportedVectorError trigger _prompt_on_error for user continuation decision
- XMP sidecars are written via write_xmp() with output_dir and overwrite parameters
- Monitor stats are collected and a run summary is printed with success/error counts and XMP output directories

## Concepts
- image processing
- XMP metadata sidecar
- vector rasterization
- batch CLI processing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_

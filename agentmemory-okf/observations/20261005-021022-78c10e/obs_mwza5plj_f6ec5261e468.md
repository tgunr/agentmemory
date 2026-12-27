---
type: CommandRun
title: Queried local image API for DXF sample directory
description: curl to http://127.0.0.1:5002/api/images returned 15 files
resource: agentmemory://observation/obs_mwza5plj_f6ec5261e468
tags: ["REST API", "image metadata", "XMP metadata", "DXF files", "commandrun"]
timestamp: 2026-11-27T17:53:43.639367+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A terminal command queried a local image metadata API at port 5002 for the DXF Samples directory. The API returned 15 image files including DXF and PNG variants, all with empty tag arrays and XMP metadata present. The result was parsed and displayed using a Python one-liner fed via stdin from curl.

## Facts
- Tool: terminal, command ran curl against local API on port 5002
- Request path: /Users/davec/Desktop/DXF/Samples
- Response: total 15 images, all with empty tags and xmp_exists=True
- File types include DXF and PNG files (previews, colorized, outline, print variants)
- Python one-liner parsed JSON and printed name, tags, xmp for each image
- Command was auto-approved after being flagged for script execution via -c flag

## Concepts
- REST API
- image metadata
- XMP metadata
- DXF files

## Files
- `/Users/davec/Desktop/DXF/Samples`

_Importance: 4 · Confidence: 1_

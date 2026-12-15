---
type: FileRead
title: Read CLASSIFICATION.md documentation
description: Overview of image-classification workflow and setup
resource: agentmemory://observation/obs_muwdzi6y_2be4e232418a
tags: ["image classification workflow", "vector rasterization pipeline", "XMP metadata sidecars", "CLIP model", "error handling semantics", "fileread"]
timestamp: 2026-10-06T07:58:09.365856+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

The documentation outlines the end-to-end workflow for image classification, including environment setup, supported file formats (including a vector pipeline for SVG/DXF), and the metadata sidecar format used for storing tags and feedback.

## Facts
- Requires `resvg` (via Homebrew) and `ezdxf` for vector support.
- Uses CLIP model (`Xenova/clip-vit-base-patch32`) with ~2.5 GB download.
- Supports raster (.png, .jpg, .webp, etc.) and vector (.svg, .dxf) formats.
- Vector files are rasterized to temporary directories before processing.
- Sidecar files produced: <name>.xmp (Adobe convention) and <name>.imgtagplus.json (tag state).
- Scan jobs exit with code 2 if any file fails (continue_on_error semantics).

## Concepts
- image classification workflow
- vector rasterization pipeline
- XMP metadata sidecars
- CLIP model
- error handling semantics

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/CLASSIFICATION.md`

_Importance: 4 · Confidence: 1_

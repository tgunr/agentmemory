---
type: file_write
title: Wrote classification documentation CLASSIFICATION.md
description: Image-classification workflow docs for imgtagplus-fork
resource: agentmemory://observation/obs_muqlkgl1_7fb724d1e509
tags: ["image classification workflow", "category taxonomy", "CLIP model", "SVG DXF rasterization pipeline", "sidecar metadata", "continue_on_error semantics", "file_write"]
timestamp: 2026-10-02T06:43:47.315006+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

A comprehensive classification document was written to the imgtagplus-fork repository, detailing the end-to-end image-classification workflow including setup, format support, the five-axis taxonomy, sidecar metadata, and error-handling semantics.

## Facts
- Wrote 5487 bytes to /Users/davec/Desktop/DXF/imgtagplus-fork/docs/CLASSIFICATION.md
- Document covers setup, supported formats, taxonomy, and user feedback for the image-classification workflow
- Taxonomy defines five axes in imgtagplus/tags.py (AXES): process, geometry_kind, material_family, machine_context, output_intent
- Supported raster formats: .png, .jpg, .jpeg, .webp, .bmp, .gif, .tiff; vector formats: .svg, .dxf
- SVG/DXF files are rasterized on the fly into temp dirs (imgtagplus-svg-* / imgtagplus-dxf-*) and removed after scan
- Sidecars written per asset: <stem>.xmp and <name>.imgtagplus.json containing derived_tags, user_tags, user_overrides, file_hash, feedback_for_future_scans
- Scan job exits code 2 when any file fails (continue_on_error semantics); exit 0 means all files succeeded
- CLIP model Xenova/clip-vit-base-patch32 (~2.5 GB) downloaded on first use; server binds 127.0.0.1:5000

## Concepts
- image classification workflow
- category taxonomy
- CLIP model
- SVG DXF rasterization pipeline
- sidecar metadata
- continue_on_error semantics

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/CLASSIFICATION.md`

_Importance: 4 · Confidence: 1_

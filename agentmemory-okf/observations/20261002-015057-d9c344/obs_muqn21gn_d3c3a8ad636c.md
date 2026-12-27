---
type: FileRead
title: Classification workflow documentation (setup, formats, taxonomy, feedback)
description: /tmp/class_view.md covers image-classification end-to-end
resource: agentmemory://observation/obs_muqn21gn_d3c3a8ad636c
tags: ["image classification workflow", "SVG/DXF rasterization pipeline", "CLIP model caching", "taxonomy axes", "sidecar metadata", "continue_on_error semantics", "fileread"]
timestamp: 2026-10-02T07:25:27.140889+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read the classification workflow doc covering setup, supported formats (raster plus SVG/DXF vector pipeline), sidecar output, taxonomy configuration, and feedback. Key details include resvg/ezdxf dependencies, CLIP model caching, SSE-based job completion, temp-dir rasterization, shared-XMP stem collision limitation, and the five AXES in imgtagplus/tags.py.

## Facts
- Package install: python3 -m venv .venv then .venv/bin/pip install -e .
- Vector support needs system tool resvg (brew install resvg) and Python package ezdxf
- CLIP model Xenova/clip-vit-base-patch32 plus tag embeddings ~2.5 GB downloaded on first use; air-gapped runs set HF_HUB_OFFLINE=1 and TRANSFORMERS_OFFLINE=1
- Server command: imgtagplus serve binds 127.0.0.1:5000; scan via POST /api/tag with JSON {"directory": path}
- Job completion announced on SSE stream GET /api/stream; GET /api/status reports only is_processing/started_at/runtime_seconds
- Scan exits code 2 if any file failed (continue_on_error), code 0 if all succeeded
- Supported raster formats: .png .jpg .jpeg .webp .bmp .gif .tiff; vector: .svg .dxf
- SVG/DXF rasterized into temp dirs imgtagplus-svg-* / imgtagplus-dxf-* under system temp, removed after conversion
- Malformed files skipped cleanly: logged as errors, counted toward non-zero exit, no sidecar output; one bad file never aborts scan
- Sidecars: <stem>.xmp (XMP metadata tags) and <name>.imgtagplus.json (derived_tags, user_tags, user_overrides, file_hash, feedback_for_future_scans)
- XMP naming limitation: same stem different extensions share one <stem>.xmp (last writer wins); JSON sidecars unaffected
- Taxonomy: five axes defined in imgtagplus/tags.py AXES: process, geometry_kind, material_family, machine_context, output_intent
- Full value catalog in CATEGORY_TAXONOMY.md at repo root; API validates requests against AXES and returns 400 for unknown axes/values

## Concepts
- image classification workflow
- SVG/DXF rasterization pipeline
- CLIP model caching
- taxonomy axes
- sidecar metadata
- continue_on_error semantics

## Files
- `/tmp/class_view.md`

_Importance: 5 · Confidence: 1_

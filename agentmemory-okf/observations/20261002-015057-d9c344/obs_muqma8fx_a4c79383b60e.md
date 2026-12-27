---
type: FileRead
title: Read class_view.md — classification workflow documentation
description: Setup, supported formats, taxonomy, and feedback for image-classification scanner
resource: agentmemory://observation/obs_muqma8fx_a4c79383b60e
tags: ["image classification", "CLIP model", "SVG/DXF rasterization", "XMP sidecar", "category taxonomy axes", "continue_on_error", "fileread"]
timestamp: 2026-10-02T07:03:49.818593+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

The document describes the imgtagplus image-classification workflow from setup through taxonomy. It details system dependencies, API and SSE endpoints, exit-code semantics, supported raster/vector formats with temp rasterization, sidecar outputs and a shared-XMP naming limitation, and the five-axis category taxonomy validated by the API. Content was truncated before the feedback section.

## Facts
- File read: /tmp/class_view.md documenting the imgtagplus image-classification workflow end to end.
- Setup requires Python venv with `pip install -e .`, system tools `resvg` (SVG rasterizer) and `ezdxf` (DXF reader), and CLIP model Xenova/clip-vit-base-patch32 (~2.5 GB) downloaded on first use.
- Air-gapped runs require pre-populated HuggingFace cache plus HF_HUB_OFFLINE=1 and TRANSFORMERS_OFFLINE=1.
- Server starts via `imgtagplus serve` on 127.0.0.1:5000; scan jobs POSTed to /api/tag with JSON {"directory": path}; completion announced on SSE stream GET /api/stream, while GET /api/status reports only is_processing/started_at/runtime_seconds.
- Scan exits with code 2 when any file failed (continue_on_error semantics); exit 0 means all files succeeded.
- Supported raster formats: .png, .jpg, .jpeg, .webp, .bmp, .gif, .tiff; vector formats: .svg, .dxf, rasterized on the fly into temp dirs imgtagplus-svg-* / imgtagplus-dxf-* then removed.
- Malformed files (truncated PNG, broken SVG, invalid/empty DXF) are skipped, logged as errors, counted toward non-zero exit code, and produce no sidecar; one bad file never aborts the scan.
- Sidecars: <stem>.xmp (XMP metadata with tags) and <name>.imgtagplus.json (derived_tags, user_tags, user_overrides, file_hash, feedback_for_future_scans).
- Known limitation: <stem>.xmp naming means two assets sharing a stem but different extensions (e.g. panel.png and panel.dxf) share one XMP (last writer wins); JSON sidecars unaffected.
- Category taxonomy uses five axes defined in imgtagplus/tags.py (AXES): process, geometry_kind, material_family, machine_context, output_intent; full catalog in CATEGORY_TAXONOMY.md; API validates requests and returns 400 for unknown axes/values.

## Concepts
- image classification
- CLIP model
- SVG/DXF rasterization
- XMP sidecar
- category taxonomy axes
- continue_on_error

## Files
- `/tmp/class_view.md`
- `imgtagplus/tags.py`
- `CATEGORY_TAXONOMY.md`

_Importance: 4 · Confidence: 1_

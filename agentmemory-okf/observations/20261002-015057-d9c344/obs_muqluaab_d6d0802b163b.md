---
type: FileRead
title: Read classification setup, formats, taxonomy, and feedback doc
description: Image classification workflow and sidecar/taxonomy details
resource: agentmemory://observation/obs_muqluaab_d6d0802b163b
tags: ["image classification workflow", "CLIP embeddings", "SVG and DXF rasterization", "HTTP API and SSE streaming", "taxonomy configuration", "XMP and JSON sidecars", "continue_on_error exit codes", "fileread"]
timestamp: 2026-10-02T06:51:25.710743+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

Read the classification documentation covering setup, supported raster and vector formats, sidecar behavior, taxonomy axes, and feedback. It documents the HTTP/SSE scan workflow, non-zero exit semantics when individual files fail, and the XMP limitation for duplicate stems. This is important for implementing or debugging the image-classification pipeline.

## Facts
- Setup uses python3 -m venv .venv and .venv/bin/pip install -e .
- Vector support requires resvg (install via brew install resvg) and ezdxf, which is installed with the package.
- The CLIP model Xenova/clip-vit-base-patch32 plus tag embeddings download on first use, about 2.5 GB; air-gapped runs can pre-populate the HuggingFace cache and set HF_HUB_OFFLINE=1 and TRANSFORMERS_OFFLINE=1.
- The server starts with imgtagplus serve and binds 127.0.0.1:5000; scans are POSTed to /api/tag with JSON such as {"directory": "/path/to/assets"}.
- Job progress is announced on the SSE stream GET /api/stream with a progress payload including done and result_status; GET /api/status only reports is_processing, started_at, and runtime_seconds.
- A scan job exits with code 2 when any file in the directory failed even though other files were processed, reflecting continue_on_error semantics; exit 0 means every file succeeded.
- Supported raster formats are .png, .jpg, .jpeg, .webp, .bmp, .gif, and .tiff; vector drawings are .svg and .dxf.
- SVG and DXF files are rasterized on the fly into temporary directories named imgtagplus-svg-* or imgtagplus-dxf-* under the system temp dir before the image model sees them; temp dirs are removed after conversion.
- Malformed files such as truncated PNGs, broken SVG markup, and invalid or empty DXFs are skipped cleanly, logged as errors, counted toward the job non-zero exit code, and produce no sidecar output; one bad file never aborts the scan.
- Sidecars are <stem>.xmp containing XMP metadata with analyzer tags and <name>.imgtagplus.json containing derived_tags, user_tags, user_overrides, file_hash, and feedback_for_future_scans.
- Known limitation: because the XMP file is named from the stem only, assets with the same stem but different extensions in one directory, such as panel.png and panel.dxf, share one <stem>.xmp and last writer wins; JSON sidecars are not affected.
- Category tags use five axes defined in imgtagplus/tags.py as AXES: process, geometry_kind, material_family, machine_context, and output_intent; the full catalog is in CATEGORY_TAXONOMY.md at the repository root.
- The API validates every request against the taxonomy and returns 400 with a precise message for unknown axes or values.

## Concepts
- image classification workflow
- CLIP embeddings
- SVG and DXF rasterization
- HTTP API and SSE streaming
- taxonomy configuration
- XMP and JSON sidecars
- continue_on_error exit codes

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/CLASSIFICATION.md`

_Importance: 4 · Confidence: 1_

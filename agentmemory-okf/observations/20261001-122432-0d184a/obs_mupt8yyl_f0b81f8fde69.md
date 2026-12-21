---
type: file_write
title: Attached BASELINE.md project documentation to kanban task
description: kanban_attach for task t_9f55ed61
resource: agentmemory://observation/obs_mupt8yyl_f0b81f8fde69
tags: ["kanban attachment", "project baseline documentation", "AI image tagging", "ONNX Runtime", "CLIP model", "XMP sidecar files", "file_write"]
timestamp: 2026-10-01T17:31:02.011463+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 5
confidence: 1
---
# Summary

A BASELINE.md markdown file was attached to kanban task t_9f55ed61 via the kanban_attach tool. The document establishes the project baseline for imgtagplus v1.0.0, including repository layout, supported formats, classification settings, runtime dependencies, baseline verification results, and known failures/gaps. The attachment succeeded with attachment_id 2.

## Facts
- Attached BASELINE.md (2604 bytes) as attachment_id 2 to kanban task t_9f55ed61
- Documentation describes imgtagplus v1.0.0, an AI image tagger fork of fl4tdotcodes/imgtagplus, established 2026-10-01
- Uses CLI ViT-B/32 via ONNX Runtime to write XMP sidecar files for DAM compatibility
- Supports jpg, jpeg, png, webp, tiff, tif, bmp, gif; no SVG or DXF planned
- Default model is CLIP with threshold 0.25, max 20 tags; Python >=3.10 required
- Baseline smoke test passed: 1/1 PNG processed with tag "flag" in 2.3s, peak 1.2 GB RAM
- Known gaps: missing pytest-asyncio, no .svg/.dxf conversion path, node_modules committed upstream, Florence-2 weights not cached

## Concepts
- kanban attachment
- project baseline documentation
- AI image tagging
- ONNX Runtime
- CLIP model
- XMP sidecar files

## Files
- `BASELINE.md`

_Importance: 5 · Confidence: 1_

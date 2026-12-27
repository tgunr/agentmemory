---
type: FileRead
title: Read main orchestrator app.py for ImgTagPlus
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muqidd73_b5a5be173269
tags: ["Python CLI orchestrator", "image tagging pipeline", "XMP sidecar metadata", "human feedback loop", "CLIP tagger", "Florence-2 VLM", "fileread"]
timestamp: 2026-10-02T05:14:17.484455+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

Read the beginning of app.py, the main orchestrator for ImgTagPlus. It reveals the module's dependency structure across converter, metadata, monitor, profiler, scanner, and tags subpackages, plus two key internal functions: feedback-driven tag refresh at scan time and tagger argument dispatch for CLIP versus Florence-2 VLMs. This establishes the core CLI-to-pipeline wiring for the project.

## Facts
- app.py is the main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI
- Imports from imgtagplus.converter: rasterize_vector, ConversionError, UnsupportedVectorError, VectorFormatError, DEFAULT_RASTER_PX, VECTOR_EXTENSIONS
- Imports from imgtagplus.metadata: compute_file_hash, read_tag_sidecar, write_tag_sidecar, write_xmp
- Imports Monitor from imgtagplus.monitor, AVAILABLE_MODELS from imgtagplus.profiler, scan from imgtagplus.scanner
- Imports TAGS, TaxonomyError, apply_feedback_at_scan, validate_axis_key from imgtagplus.tags
- _refresh_scan_feedback() applies persisted human feedback to derived_tags at scan time, persists surviving axes as unvetted user tags, and never aborts a scan on failure
- _tag_with() dispatches tagger.tag_image differently: CLIP uses tags/threshold/max_tags; Florence-2 VLMs ignore tags and threshold
- File content was truncated after line ~109

## Concepts
- Python CLI orchestrator
- image tagging pipeline
- XMP sidecar metadata
- human feedback loop
- CLIP tagger
- Florence-2 VLM

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_

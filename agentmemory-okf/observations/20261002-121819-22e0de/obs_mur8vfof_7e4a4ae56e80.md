---
type: decision
title: Final Diagnosis and Implementation Plan for Tag Sidecar Persistence
description: Definitive instructions for resolving the gap in derived tag persistence
resource: agentmemory://observation/obs_mur8vfof_7e4a4ae56e80
tags: ["CLIP label mapping", "Taxonomy axes", "Sidecar file persistence", "Hash-prefix bucketing", "Derived tags", "decision"]
timestamp: 2026-10-02T17:36:10.524117+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 9
confidence: 1
---
# Summary

The agent is provided with a finalized diagnosis to prevent redundant investigation. The task is to implement CLIP-to-taxonomy mapping in `tags.py`, update the scan loop in `app.py` to persist sidecars, and ensure feedback applies to similar files via hash-prefix bucketing.

## Facts
- The scan loop in `app.py:352-359` calls `write_xmp` and `_refresh_scan_feedback` but fails to call `write_tag_sidecar`.
- `tags.py` and `metadata.py` contain necessary primitives (`make_derived_tag`, `write_tag_sidecar`, etc.) but lack the mapping logic.
- The core missing component is a CLIP-label to taxonomy-axis mapping (axes: process, geometry_kind, material_family, machine_context, output_intent).
- Current test baseline is 113 passing tests.

## Concepts
- CLIP label mapping
- Taxonomy axes
- Sidecar file persistence
- Hash-prefix bucketing
- Derived tags

## Files
- `app.py`
- `tags.py`
- `metadata.py`

_Importance: 9 · Confidence: 1_

---
type: file_edit
title: Patched raster-inlay-previews skill guidance on epoxy pocket rendering
description: Single-operation skill_manage patch replaced coloring rule with stricter pocket/materials rules
resource: agentmemory://observation/obs_mx9gk6ji_60348c848ef0
tags: ["epoxy inlay preview rendering", "raster inlay previews skill", "pocket detection and segmentation", "Shuffle region geometry stability", "threshold ambiguity in mask detection", "solid palette color assignment", "skill_manage patch", "file_edit"]
timestamp: 2026-12-04T20:50:38.238635+00:00
source: agentmemory
session_id: 20261204_144636_2ee081
importance: 6
confidence: 1
---
# Summary

The raster-inlay-previews skill was patched to tighten how epoxy preview pockets are detected and colored. The revised rule mandates one solid palette color per genuine discrete pocket with black background and linework, forbids artificial subdivision of connected fields, and requires verified geometry/labels to separate enclosed background from epoxy. Ambiguous labeling must be flagged for review, and Shuffle must preserve region geometry since a faint or open stroke can merge a pocket without triggering a threshold warning.

## Facts
- tool_name: skill_manage; tool_call_id: call_XuKzkbH5KXAZXlQSYo5BHzWZ; status ok, 239 ms, no error
- Operation action: patch on skill "raster-inlay-previews"; operations_applied: 1; file_path reported as null
- New rule: render each genuine discrete pocket as one solid palette color; background and linework are black
- New rule: never subdivide a connected field to invent pockets or imply real cuts, even for demonstration
- New rule: distinguish enclosed background from epoxy using verified design-specific labels or source geometry; nesting depth, relative area, or threshold stability alone cannot establish material
- New rule: if labeling is ambiguous, flag for review rather than color the field
- New rule: preserve region geometry on Shuffle; a faint/open stroke may merge a true pocket into its surroundings without a detectable threshold warning
- Removed prior guidance allowing subdivision of a single connected field for visual demonstration using interior-distance-informed seeds and multi-source geodesic growth constrained to its mask, with boundaries labeled illustrative
- Prior guidance had required discrete solid colors like stained glass, never gradient or blended rainbow, keeping design black, and never adding black outlines absent from the design

## Concepts
- epoxy inlay preview rendering
- raster inlay previews skill
- pocket detection and segmentation
- Shuffle region geometry stability
- threshold ambiguity in mask detection
- solid palette color assignment
- skill_manage patch

## Files
- `raster-inlay-previews`

_Importance: 6 · Confidence: 1_

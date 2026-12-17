---
type: file_write
title: Create CAD pattern classifier skill
description: Implementation of DXF batch classification script and taxonomy
resource: agentmemory://observation/obs_mule07qi_2cea42563562
tags: ["DXF file classification", "ezdxf geometry analysis", "geometric digest", "CAD taxonomy", "file_write"]
timestamp: 2026-09-28T15:13:14.533907+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

A new skill 'cad-pattern-classifier' was implemented. It provides a Python-based utility to batch-process DXF files, generating digests and verdicts based on geometric features and layer information.

## Facts
- Created scripts/batch_classify.py to classify DXF files using ezdxf.
- The classifier uses geometry digests (entity counts, closed/open ratios, bounding boxes, area distributions) to categorize files.
- Labels include: ornament, mechanical_profile, toolpath, sheet_drawing, artwork, and unknown.
- Created references/taxonomy.md to document classification definitions.

## Concepts
- DXF file classification
- ezdxf geometry analysis
- geometric digest
- CAD taxonomy

## Files
- `scripts/batch_classify.py`
- `references/taxonomy.md`

_Importance: 5 · Confidence: 1_

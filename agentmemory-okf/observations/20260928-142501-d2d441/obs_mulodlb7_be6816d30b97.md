---
type: FileRead
title: Read CAD pattern classifier scoring logic
description: batch_classify.py lines 201-280
resource: agentmemory://observation/obs_mulodlb7_be6816d30b97
tags: ["CAD pattern classification", "DXF file analysis", "multi-label classification", "fileread"]
timestamp: 2026-09-28T20:03:34.809522+00:00
source: agentmemory
session_id: 20260928_142501_d2d441
importance: 4
confidence: 1
---
# Summary

The agent read the latter portion of batch_classify.py, revealing the CAD/DXF pattern classification scoring rules, multi-label selection logic with a 0.55 confidence floor, preview integration via dxf-colorize, and the CLI entry point. This defines how geometry features (lines, splines, hatches, text counts) map to pattern labels.

## Facts
- File path: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
- Classification labels include sheet_drawing (0.82), artwork (0.72), toolpath (0.78), linework (0.55), tile (0.8), ornament (0.7/0.75), and unknown (0.3)
- Multi-label selection keeps candidates with confidence >= 0.55 or the primary label, ordered by confidence descending
- maybe_preview() calls external dxf-colorize tool with --mode palette --hatch --outdir arguments
- main() uses argparse with files, --outdir, --preview, and --taxonomy arguments

## Concepts
- CAD pattern classification
- DXF file analysis
- multi-label classification

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 4 · Confidence: 1_

---
type: FileRead
title: Read batch_classify.py lines 240-289
description: DXF CAD pattern classifier script, Hermes skills directory
resource: agentmemory://observation/obs_muloizph_5bf793d164b7
tags: ["subprocess external tool invocation", "argparse CLI argument parsing", "DXF CAD file classification", "custom PATH executable lookup", "fileread"]
timestamp: 2026-09-28T20:07:46.748338+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

Read the middle portion of batch_classify.py, revealing preview generation via an external dxf-colorize command, a custom PATH search helper, and the start of main() with CLI argument handling and default output directory setup. The read was truncated at line 289, with a hint to continue at offset 290.

## Facts
- File path: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
- File is 328 lines total, 11119 bytes; this read shows lines 240-289
- maybe_preview() calls external "dxf-colorize" tool via subprocess.run with --mode palette --hatch --outdir flags
- shutil_which() manually searches PATH directories for an executable, reimplementing shutil.which behavior
- main() uses argparse with --outdir (default "-"), --preview flag, --taxonomy comma-separated labels
- Default output dir is ~/.hermes/cache/scratch/dxf-classifier-out, created with parents=True, exist_ok=True
- LABEL_DEFS and DEFAULT_LABELS are referenced but defined earlier in the file (not visible in this read)

## Concepts
- subprocess external tool invocation
- argparse CLI argument parsing
- DXF CAD file classification
- custom PATH executable lookup

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 4 · Confidence: 1_

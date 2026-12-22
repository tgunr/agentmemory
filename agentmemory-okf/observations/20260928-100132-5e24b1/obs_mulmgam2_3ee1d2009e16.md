---
type: FileRead
title: Read batch_classify.py lines 245-279
description: CAD pattern classifier script preview and CLI setup
resource: agentmemory://observation/obs_mulmgam2_3ee1d2009e16
tags: ["Python subprocess execution", "argparse CLI argument parsing", "DXF colorization", "CAD pattern classification", "fileread"]
timestamp: 2026-09-28T19:09:41.687942+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

Read the middle portion of batch_classify.py, revealing the maybe_preview helper that invokes a dxf-colorize subprocess, a custom shutil_which PATH lookup, and the beginning of main() with argparse configuration for file classification. The file is 322 lines total and was truncated, requiring another read to see the rest.

## Facts
- File: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
- Total lines: 322, file size: 10972 bytes, read truncated at line 279
- maybe_preview() calls external dxf-colorize tool with --mode palette --hatch flags
- shutil_which() is a manual PATH lookup reimplementing shutil.which behavior
- main() uses argparse with files (positional), --outdir, --preview, --taxonomy args
- Read output suggests continuing at offset=280 for remaining lines

## Concepts
- Python subprocess execution
- argparse CLI argument parsing
- DXF colorization
- CAD pattern classification

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 3 · Confidence: 1_

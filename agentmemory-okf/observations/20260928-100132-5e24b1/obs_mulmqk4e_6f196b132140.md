---
type: FileRead
title: Read main() of batch_classify.py (lines 268-317)
description: DXF CAD pattern classifier CLI entry point
resource: agentmemory://observation/obs_mulmqk4e_6f196b132140
tags: ["argparse CLI argument parsing", "batch file processing pipeline", "DXF digest and verdict JSON output", "taxonomy label resolution with defaults", "fileread"]
timestamp: 2026-09-28T19:17:40.571014+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

Read the main() function of batch_classify.py, which implements a CLI for batch classifying DXF CAD files. The function parses input files and taxonomy labels, computes digests, runs classification, and writes digest/verdict JSON outputs plus optional previews. This establishes the core batch processing pipeline for the CAD pattern classifier skill.

## Facts
- File: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
- main() uses argparse with positional "files", --outdir (default "-"), --preview flag, --taxonomy comma-separated labels
- Labels default to DEFAULT_LABELS when --taxonomy is empty; otherwise looked up in LABEL_DEFS with fallback to the label string itself
- Default output directory: ~/.hermes/cache/scratch/dxf-classifier-out, created with parents=True, exist_ok=True
- Per-file flow: existence check -> digest_file() -> write {stem}_digest.json -> classify_digest() -> write {stem}_verdict.json -> optional maybe_preview()
- Summary records file, primary_pattern, confidence, patterns, and preview path for each processed file
- File has 322 total lines; read was truncated at line 317, hint suggests offset=318 to continue

## Concepts
- argparse CLI argument parsing
- batch file processing pipeline
- DXF digest and verdict JSON output
- taxonomy label resolution with defaults

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 3 · Confidence: 1_

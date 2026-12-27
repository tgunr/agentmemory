---
type: FileRead
title: Batch classify script main loop (lines 285-324)
description: Processing DXF files: digest, classify, optional preview, write verdict JSON
resource: agentmemory://observation/obs_mulojam9_a76d2cc774b4
tags: ["batch classification pipeline", "DXF digest and verdict JSON", "colorized file filtering", "fileread"]
timestamp: 2026-09-28T20:08:00.892564+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The tail of batch_classify.py implements the core per-file pipeline: digest generation, classification, optional preview, and verdict persistence, ending with a JSON summary to stdout. Files are skipped if missing or already colorized; deduplication prevents reprocessing the same path.

## Facts
- Script reads list of file paths from args.files, skips missing files and _colorized.dxf suffixes, deduplicates via seen set
- Creates default output dir ~/.hermes/skills/.../output when args.outdir is "-"; otherwise uses args.outdir
- For each file: computes digest via digest_file, writes {stem}_digest.json, classifies via classify_digest(digest, labels), writes {stem}_verdict.json
- Optionally generates preview via maybe_preview when args.preview is set
- Prints JSON summary array with file, primary_pattern, confidence, patterns, preview fields

## Concepts
- batch classification pipeline
- DXF digest and verdict JSON
- colorized file filtering

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 4 · Confidence: 1_

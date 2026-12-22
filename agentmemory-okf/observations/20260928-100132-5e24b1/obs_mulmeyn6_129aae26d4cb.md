---
type: file_edit
title: Changed preview directory argument in batch_classify.py
description: batch_classify.py: maybe_preview now receives p.parent instead of dout
resource: agentmemory://observation/obs_mulmeyn6_129aae26d4cb
tags: ["batch classify script", "preview directory path", "maybe_preview function call", "file_edit"]
timestamp: 2026-09-28T19:08:39.518508+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

A patch edited batch_classify.py so the preview generation function now uses the source file's parent directory (p.parent) as the output directory instead of the digest output directory (dout). This affects where preview artifacts are written when --preview is enabled. The edit was a single-line substitution and passed linting.

## Facts
- Modified /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
- Changed maybe_preview(p, dout) to maybe_preview(p, p.parent)
- Change occurs in the args.preview block after digest and verdict JSON writing
- Patch applied successfully; lint status ok

## Concepts
- batch classify script
- preview directory path
- maybe_preview function call

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Inlay investigation synthetic and browser tests run
description: Tests in /Users/davec/.hermes/cache/scratch/inlay_investigation/
resource: agentmemory://observation/obs_mx9ap6vs_2c1d04b85c15
tags: ["inlay detection", "CV region masking", "monochrome image processing", "adaptive threshold", "commandrun"]
timestamp: 2026-12-04T18:06:34.264369+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

Synthetic and browser test suites for the inlay investigation ran successfully. Most cases pass, including nested parity, large inlay, split fallback, nonmonochrome fallback, nested black island, and adaptive threshold. Two limitations are confirmed: a gap can silently lose an inlay, and a one-pixel gap silently suppresses the second shape even when status reports ok.

## Facts
- synthetic_tests.py and prepare_node.py executed via miniconda Python, then browser_tests.cjs via node; exit code 0
- nesting case: status ok, 2 regions, 28.948% selected, depths 1:1, 3:2, 5:1, outside_edge_labels [1]
- large_inlay case: status ok, 1 region, 68.631% selected, depths 1:1, 3:1
- split_background case: status fallback, reason "ambiguous multi-part or edge-touching outer region", dominant_share 0.501, visible_share 0.998, accepted false
- one_broken_inlay case: status ok, 1 region, 5.439% selected
- colored_input case: status fallback, reason "nonmonochrome"
- 19 samples converted to grayscale raw, all opaque monochrome
- CV region masks pixel-identical for masks 1, 12, and 13 (sizes 120, 72, 218)
- Confirmed limitation: a gap silently loses an inlay; one-pixel gap silently suppresses the second shape despite status ok

## Concepts
- inlay detection
- CV region masking
- monochrome image processing
- adaptive threshold

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/synthetic_tests.py`
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/prepare_node.py`
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/browser_tests.cjs`

_Importance: 5 · Confidence: 1_

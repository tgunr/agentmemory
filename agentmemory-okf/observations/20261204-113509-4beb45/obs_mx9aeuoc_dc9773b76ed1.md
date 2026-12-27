---
type: CommandRun
title: Ran aa_comparison.py image segmentation evaluation
description: Compared recall, precision, and IoU across alpha min blue thresholds
resource: agentmemory://observation/obs_mx9aeuoc_dc9773b76ed1
tags: ["image segmentation evaluation", "recall precision IoU metrics", "alpha threshold comparison", "commandrun"]
timestamp: 2026-12-04T17:58:31.884987+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

A Python image segmentation comparison script was run, outputting per-threshold performance metrics across three vector_pixel configurations. Higher alpha min blue values reduce false positives and increase precision but decrease recall, with vector_pixel group 12 showing the strongest overall results (up to 98.55% precision, 98.11% recall).

## Facts
- Script executed: /opt/homebrew/Caskroom/miniconda/base/bin/python /Users/davec/.hermes/cache/scratch/inlay_investigation/aa_comparison.py
- Tested vector_pixel groups: 1, 12, 13
- Alpha min blue thresholds tested: 1, 16, 32, 64, 128, 200
- Metrics reported: true positives (tp), false positives (fp), recall%, precision%, iou%
- Exit code 0, no errors, duration 426ms

## Concepts
- image segmentation evaluation
- recall precision IoU metrics
- alpha threshold comparison

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/aa_comparison.py`

_Importance: 5 · Confidence: 1_

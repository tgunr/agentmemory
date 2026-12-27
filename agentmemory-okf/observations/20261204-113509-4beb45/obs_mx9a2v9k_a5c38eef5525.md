---
type: CommandRun
title: Vector vs raster comparison script executed
description: Ran compare_vector_raster.py on three files/frames and printed pixel/entity metrics
resource: agentmemory://observation/obs_mx9a2v9k_a5c38eef5525
tags: ["vector raster comparison", "pixel metrics precision recall IoU", "entity matching and fragmentation analysis", "commandrun"]
timestamp: 2026-12-04T17:49:12.776365+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script compared vector source entities against raster regions across three frames. It reported high precision but lower recall (65-92%) with measurable false negatives, and identified fragmented entities in file 1 and file 13, indicating vector-to-raster alignment gaps worth investigating.

## Facts
- Command: python /Users/davec/.hermes/cache/scratch/inlay_investigation/compare_vector_raster.py, exit code 0, no error
- File 1 frame 70: precision 99.98%, recall 72.49%, IoU 72.48%, 132 source entities, 120 raster regions, 8 fragmented entities
- File 12 frame 85: precision 100.0%, recall 91.57%, IoU 91.57%, 73 source entities, 72 raster regions, 0 fragmented entities
- File 13 frame 15A: precision 99.99%, recall 65.15%, IoU 65.15%, 234 source entities, 218 raster regions, 10 fragmented entities
- Union and evenodd pixel metrics were nearly identical across all files

## Concepts
- vector raster comparison
- pixel metrics precision recall IoU
- entity matching and fragmentation analysis

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/compare_vector_raster.py`

_Importance: 5 · Confidence: 1_

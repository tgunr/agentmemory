---
type: file_write
title: Synthetic test script for raster_prototype inlay investigation written
description: /Users/davec/.hermes/cache/scratch/inlay_investigation/synthetic_tests.py
resource: agentmemory://observation/obs_mx9adp6j_13e50e54411c
tags: ["synthetic image testing", "raster_prototype", "inlay detection", "false confidence limitation", "file_write"]
timestamp: 2026-12-04T17:57:38.107630+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 4
confidence: 1
---
# Summary

A synthetic Python test file was created to investigate raster_prototype inlay behavior using OpenCV and PIL-generated images. It validates nested panel logic, large inlay detection, background splitting fallback, and non-monochrome input handling, while explicitly documenting a known false-confidence limitation where gaps in shapes can silently lose an inlay. LSP diagnostics flagged missing dependencies (cv2, prototype) and optional subscript errors since the scratch environment may not have those modules installed.

## Facts
- 2011 bytes written to /Users/davec/.hermes/cache/scratch/inlay_investigation/synthetic_tests.py
- Tests cover nested panels, large inlay, split background fallback, broken inlay, and nonmonochrome input fallback
- Known limitation confirmed: a gap in a shape silently loses an inlay (false confidence)
- Pyright diagnostics report unresolved imports cv2 and prototype, plus None subscriptable errors
- Test assertions verify region counts, pixel colors, status values ('ok'/'fallback'), and selected_pct > 65

## Concepts
- synthetic image testing
- raster_prototype
- inlay detection
- false confidence limitation

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/synthetic_tests.py`

_Importance: 4 · Confidence: 1_

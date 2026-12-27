---
type: file_write
title: Wrote clean.py for cut-ready composite processing
description: Speck removal, island bridging, 4-connectivity check, PBM output for potrace
resource: agentmemory://observation/obs_mxmbjhvn_a1e5dbd8719e
tags: ["connected components", "image processing", "potrace", "speck removal", "bridging islands", "PBM", "file_write"]
timestamp: 2026-12-13T20:51:08.483407+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 1
---
# Summary

Added a Python script to clean a composite mask for cutting: it removes small specks, bridges floating islands to the main body using a distance-transform-guided stroke, confirms a single 4-connected piece, and writes a PBM file suitable for potrace. It also saves a preview PNG.

## Facts
- Created /tmp/lp5/clean.py (2950 bytes, lint ok)
- Input: /tmp/lp5/02_art_5x1.png; outputs /tmp/lp5/02_cut.pbm and /tmp/lp5/02_cut_preview.png
- MIN_AREA=150 px speck threshold; BRIDGE_W=7 px stroke for island bridging
- Labels components with 8-connectivity (S4 all-ones 3x3); verifies single 4-connected component separately
- fix() iterates up to 25x: drops components under 150px, bridges larger islands to main body via distance transform + PIL line

## Concepts
- connected components
- image processing
- potrace
- speck removal
- bridging islands
- PBM

## Files
- `/tmp/lp5/clean.py`

_Importance: 5 · Confidence: 1_

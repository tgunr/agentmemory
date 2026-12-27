---
type: file_write
title: Wrote expected_masks.py to generate expected masks from segment NPZs
description: Scratch investigation script under inlay_investigation
resource: agentmemory://observation/obs_mx9amk2l_ae165a419e79
tags: ["connected components", "NPZ segmentation", "mask generation", "file_write"]
timestamp: 2026-12-04T18:04:31.389598+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 3
confidence: 1
---
# Summary

A new scratch script was created to derive expected masks from segmentation NPZ files by filtering connected components (non-edge, area at least 8, excluding index 2) and serializing each mask as raw bytes. This supports the inlay investigation by producing reference expected outputs for comparison.

## Facts
- Wrote 558 bytes to /Users/davec/.hermes/cache/scratch/inlay_investigation/expected_masks.py
- Script processes seg_1.npz, seg_12.npz, seg_13.npz in /Users/davec/.hermes/cache/scratch/inlay_investigation
- Filters connected components: excludes edge-touching components, area less than 8, and component index 2
- Writes resulting binary masks as raw bytes to raw/expected/{1,12,13}.mask
- Lint and write verification passed; directories created

## Concepts
- connected components
- NPZ segmentation
- mask generation

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/expected_masks.py`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Run region_depths.py on inlay investigation DXF dataset
description: Computes region hierarchy counts and max label depths per DXF image
resource: agentmemory://observation/obs_mx9a5kop_3813bdf3bc0c
tags: ["DXF region hierarchy", "inlay investigation", "nesting depth analysis", "commandrun"]
timestamp: 2026-12-04T17:51:19.033415+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 4
confidence: 1
---
# Summary

Ran the region_depths analysis over the inlay investigation DXF PNG set. It reports per-file region hierarchy counts by nesting depth (0-3) and valid label max depths, with level-3 regions dominating counts. Layered panel has the deepest level-1 labels (46) and most level-3 regions (554); 13.dxf has the highest valid label max depth (218).

## Facts
- Script: /Users/davec/.hermes/cache/scratch/inlay_investigation/region_depths.py
- Processed 5 DXF PNG files: 1, 12, 13, others/Circular__e101, others/Layered__Panel1__Panel1
- 1.dxf.png: hierarchies {0:1, 1:1, 2:114, 3:291}; valid label max depth {1:1, 3:120}
- 12.dxf.png: hierarchies {0:1, 1:1, 2:73, 3:79}; valid label max depth {1:1, 3:72}
- 13.dxf.png: hierarchies {0:1, 1:1, 2:169, 3:876}; valid label max depth {1:1, 3:218}
- Circular__e101.dxf.png: hierarchies {0:1, 1:2, 2:25, 3:51}; valid label max depth {1:1, 3:28}
- Layered__Panel1__Panel1.dxf.png: hierarchies {0:35, 1:53, 2:54, 3:554}; valid label max depth {1:46, 3:144}
- Depths are 0-3 nesting levels; level 3 dominates region counts in all files
- Exit code 0, no errors, runtime 679ms

## Concepts
- DXF region hierarchy
- inlay investigation
- nesting depth analysis

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/region_depths.py`

_Importance: 4 · Confidence: 1_

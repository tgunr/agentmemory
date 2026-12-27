---
type: file_edit
title: Fix depth scoring denominator in flat-inlay placement
description: index.php score calculation for grid cell best-position selection
resource: agentmemory://observation/obs_mx9fqkrr_0f956f4c23c2
tags: ["depth scoring", "grid cell placement", "flat inlay algorithm", "file_edit"]
timestamp: 2026-12-04T20:27:36.999379+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A placement-scoring expression was updated to normalize depth by spec.scale instead of the derived per-cell dimension. This affects which candidate position wins each grid cell during the flat-inlay depth-based selection pass.

## Facts
- Edited /tmp/hermes-verify-flat-inlay.A1vAPhJM/index.php (resolved /private/tmp/hermes-verify-flat-inlay.A1vAPhJM/index.php)
- Old expression: depth[p]/Math.min(box[2]/spec.cols,box[3]/spec.rows)-.15*(dx*dx+dy*dy)
- New expression: depth[p]/spec.scale-.15*(dx*dx+dy*dy)
- Change replaces computed cell size (min of box width/cols and box height/rows) with spec.scale as the depth normalization factor
- Patch succeeded; no linter available for .php

## Concepts
- depth scoring
- grid cell placement
- flat inlay algorithm

## Files
- `/tmp/hermes-verify-flat-inlay.A1vAPhJM/index.php`

_Importance: 5 · Confidence: 1_

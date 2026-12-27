---
type: file_edit
title: Rewrite build_tile rail placement in geometry.lua
description: Symmetric magnet rails grown from center, validated against polygon
resource: agentmemory://observation/obs_mupos4jn_e275d9cc412b
tags: ["magnet rails", "polygon inset validation", "symmetric placement", "octagon geometry", "file_edit"]
timestamp: 2026-10-01T15:25:57.631658+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 6
confidence: 1
---
# Summary

Replaced the previous asymmetric rail loop with a symmetric grow-from-center algorithm. Rails are now grown outward until a candidate overhangs the real polygon, then mirrored, guaranteeing no overhanging rails on octagon facets. Placement validated per-corner against inset_from_poly rather than a bounding circle.

## Facts
- File: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua
- build_tile() now sizes hole grid by inscribed circle minus inset, clipping radially via grid_holes
- Rail count coerced with math.max(0, math.floor(opts.rail_count or 4))
- Defaults: rail_len=20, rail_width=10, rail_depth=3, rail_margin=4
- edge distance = inradius - inset - rail_width/2
- fits() tests all four rail corners against inset_from_poly(outline, ...) >= inset
- Rails grow outward from center on one side until a candidate no longer fits, then mirror offsets from -half to +half by step
- Bottom/top edges emit rot 0 and 90; left/right edges emit rot 90 and 0
- label block preserved: requires label_w and label_h > 0

## Concepts
- magnet rails
- polygon inset validation
- symmetric placement
- octagon geometry

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua`

_Importance: 6 · Confidence: 1_

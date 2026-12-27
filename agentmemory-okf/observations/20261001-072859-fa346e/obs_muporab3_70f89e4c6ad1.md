---
type: file_edit
title: Rail placement rewritten to validate against polygon outline
description: com.davec.multiboard/lib/geometry.lua rail generation logic
resource: agentmemory://observation/obs_muporab3_70f89e4c6ad1
tags: ["polygon inset validation", "rail placement geometry", "symmetric outward walk", "corner clearance", "file_edit"]
timestamp: 2026-10-01T15:25:18.444780+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 7
confidence: 1
---
# Summary

Changed rail generation from a closed-form circular inradius calculation to iterative polygon-aware placement. This fixes overhang on non-circular shapes like octagons where a rail could clear the inscribed circle yet still protrude past a corner facet. Placement now validates each rail's four corners against the actual outline using inset_from_poly, guaranteeing real clearance.

## Facts
- Replaced inscribed-circle bounding approximation with inset_from_poly(outline, px, py) polygon clearance check
- Rail corners (four extremes in world space) each tested against inset threshold; rail rejected if any corner fails
- Rails walk outward from center by step = rl + margin, breaking on first non-fitting rail for symmetry
- Added negative-side seeding loop (i==0 skipped) to center the pattern
- Each edge gets four rails per accepted step: top/bottom horizontal and left/right vertical, rotated accordingly
- edge distance computed as inradius - inset - rw/2; count capped at opts.rail_count (default 4)

## Concepts
- polygon inset validation
- rail placement geometry
- symmetric outward walk
- corner clearance

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua`

_Importance: 7 · Confidence: 1_

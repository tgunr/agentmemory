---
type: FileRead
title: Tactile indicator band reference for OpenSCAD
description: Skill openscad-cad, file references/tactile-indicator-band.md
resource: agentmemory://observation/obs_mtam9ita_d478b101f504
tags: ["OpenSCAD CSG", "tactile indicator band", "non-CSG bump placement", "OpenSCAD for-loop scoping", "fileread"]
timestamp: 2026-08-26T21:39:15.451426+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

Retrieved reference documentation for a tactile rotation indicator design pattern in OpenSCAD. The file describes a verified recipe for adding bump-based rotation detection to a cylindrical flanged part, including exact measurements, CSG pitfalls, and verification steps. This matters as reusable prior art for tactile indicator implementations.

## Facts
- Original flanged standoff: body OD 39.78 mm, thread major Ø 39.78 mm, minor Ø 36.31 mm, pitch ~1.06 mm, height 31.70 mm, flange OD 50 mm, flange height 3 mm.
- Extension: solid bottom plug 12.7 mm long, Ø 36.31 mm filling minor-diameter bore.
- Indicator band at z = EXT + 3, height 12 mm, with 12 bumps at 30° intervals, each cylinder r = 1.2 mm, h = 1.2 mm on body outer surface (BODY_R_OUTER = 19.892 mm).
- Non-CSG bump placement uses rotate/translate/cylinder without difference() or union() to avoid non-manifold results.
- OpenSCAD for-loop scoping pitfall: variable bound in for header is not reliably visible inside conditional filter in list comprehension; precompute angle list explicitly.
- Verification: mesh.is_watertight → True, zero open edges, 12 bumps at expected intervals, smooth body surface between bumps spans full 360°.
- Base.stl at z=14-28: outer_r ≈ 19.892 mm, inner_r ≈ 15.991 mm via 92nd and 8th percentile of vertex radii.

## Concepts
- OpenSCAD CSG
- tactile indicator band
- non-CSG bump placement
- OpenSCAD for-loop scoping

## Files
- `references/tactile-indicator-band.md`

_Importance: 5 · Confidence: 1_

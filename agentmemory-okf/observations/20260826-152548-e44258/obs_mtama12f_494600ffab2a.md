---
type: file_write
title: Wrote tactile rotation indicator reference for OpenSCAD skill
description: references/tactile-indicator-band.md in openscad-cad skill
resource: agentmemory://observation/obs_mtama12f_494600ffab2a
tags: ["OpenSCAD", "minkowski fusion", "tactile rotation indicator", "CAD reference documentation", "file_write"]
timestamp: 2026-08-26T21:39:39.109312+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

A reference markdown file was authored for the openscad-cad skill, documenting a final verified OpenSCAD recipe for a tactile rotation indicator band on a flanged cylindrical standoff. The design uses an external collar with minkowski fusion to create one watertight solid, with bumps placed well outside the body OD per user requirements, and includes measurements, working OpenSCAD code, and a list of failed approaches to avoid repeating.

## Facts
- File written: references/tactile-indicator-band.md at /Users/davec/.hermes/skills/software-development/openscad-cad/references/tactile-indicator-band.md
- Topic: External collar + minkowski fusion tactile rotation indicator for cylindrical parts with unreachable flange
- Key requirement: bumps must be outside body OD, zero vertices with r < 18 mm (nothing near bore)
- BODY_R = 19.892 mm measured from STL vertex cloud at band height z=14-28
- Collar: external ring shell r 19.892 → 23.892 mm, thickness 4 mm, height 14 mm
- Bumps: 12 at 30° intervals, tip r ≈ 26.5 mm, cross-section radius 2.5 mm
- Method: minkowski() fusion of 12 rotated sectors + small sphere for watertight single solid
- Failed approaches documented: separate cylinder bumps, overlapping spheres (genus 229), over-penetrating bumps

## Concepts
- OpenSCAD
- minkowski fusion
- tactile rotation indicator
- CAD reference documentation

## Files
- `/Users/davec/.hermes/skills/software-development/openscad-cad/references/tactile-indicator-band.md`

_Importance: 5 · Confidence: 1_

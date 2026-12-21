---
type: file_edit
title: Fixed OpenSCAD scoop porting formula in gridfinity skill doc
description: Patch to references/gridfinity-scoop-port.md corrects an upside-down scoop placement
resource: agentmemory://observation/obs_msswzm5q_37c0ee99c568
tags: ["OpenSCAD", "coordinate frame mismatch", "bounding-box probe", "mirror transformation", "module porting", "Gridfinity", "file_edit"]
timestamp: 2026-08-14T12:19:37.833118+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 7
confidence: 1
---
# Summary

The openscad-cad skill doc was patched to correct a documented coordinate-frame mismatch that caused a scoop cut to land upside down in a Gridfinity cavity. The old formula used 2*cavity_height and was replaced with the verified +cavity_height lift plus Y mirror, backed by bounding-box probes.

## Facts
- Reference solid `_compartment_scoop([40,40,40], 1)` has bbox X -20..20, Y -20..0, Z -40..-20: it occupies the lower half of its Z extent (−size..−size/2) on the −Y wall, with floor at z=0.
- Extended `basic_cavity` builds upward from positive Z (floor at z=floorht, top at floorht+cavityHeight), front wall on +Y, so a verbatim scoop copy lands below/behind the cavity and produces an invisible cut ("upside down").
- Old documented formula was wrong: `translate([0,0,cavity_floor_z])` with `2*cavity_height` filled the whole cavity and landed at the top, still upside-down.
- Verified new formula: `translate([0, 0, cavity_floor_z + cavity_height])` then `mirror([0, 1, 0])` then `_compartment_scoop([inner_width, inner_depth, cavity_height], scoop_percent)` — passes size_mm.z = cavity_height and lifts by +cavity_height so the lower half maps onto the cavity's bottom half.
- Probe of that call with size_mm.z=30, floorht=0.8 placed the solid at Z 0.8..15.8, Y 6..21, i.e. bottom-front of the cavity, matching the reference.
- Fix belongs in the porting wrapper relocation, not re-deriving a cylinder cut by hand; always confirm with a bounding-box probe.
- Skill patch reported success with 1 replacement in references/gridfinity-scoop-port.md.

## Concepts
- OpenSCAD
- coordinate frame mismatch
- bounding-box probe
- mirror transformation
- module porting
- Gridfinity

## Files
- `references/gridfinity-scoop-port.md`

_Importance: 7 · Confidence: 1_

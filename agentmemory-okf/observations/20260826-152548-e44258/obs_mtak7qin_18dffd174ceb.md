---
type: file_write
title: Created threaded standoff SCAD with extended bottom and tactile detents
description: OpenSCAD script extending a flanged standoff by 12.7mm and adding touchable orientation bumps
resource: agentmemory://observation/obs_mtak7qin_18dffd174ceb
tags: ["OpenSCAD", "STL import", "3D printing", "threaded standoff", "tactile orientation features", "detent bumps", "rotate_extrude", "file_write"]
timestamp: 2026-08-26T20:41:52.893468+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

A new OpenSCAD file was created to extend a threaded flanged standoff downward by 12.7mm and add tactile detent bumps plus a flat reference zone for orientation by touch. The geometry is built by unioning a plug, the imported original base shifted upward, and an indicator band placed just above the flange. This matters because the extension keeps adhesive below the threads while the tactile features let a user confirm orientation without sight.

## Facts
- Wrote /Users/davec/standoff_project/threaded_standoff_with_indicator.scad (2822 bytes), verified written; lint skipped because no linter supports .scad files.
- Script is OpenSCAD with $fn = 96 and is meant to be previewed with F5 and rendered to STL with F6.
- Extends the original bottom by EXT = 12.7mm (1/2 inch) so pooled epoxy stays below the threads; original base imported from base_centered.stl (source model /Volumes/projects/3D/Paint Cones/base.stl).
- Sets BODY_R = 18.155, the original inner bore radius equal to the thread minor radius, used for the solid plug cylinder filling the bore.
- Indicator band uses DETENT_INTERVAL = 30 degrees, DETENT_SIZE = 1.2mm bump height, FLAT_WIDTH = 60 degrees, FLAT_CENTER = 0 degrees, FLAT_LENGTH = 12mm; DETENT_WIDTH = 6mm is declared but not referenced in the geometry.
- Original geometry: flange z=0..3 with OD 50mm and ID 48mm; body z=3..19 with OD 39.78mm and a 36.31mm threaded bore.
- Assembly unions a solid plug from z=0 to z=EXT, the original base translated up by EXT, and the indicator band translated to z = EXT + 3 (just above the flange).
- indicator_band() builds a flat sector via difference/rotate_extrude and places 30-degree-spaced cylindrical bumps only outside the flat half-width by computing wrapped angular distance.

## Concepts
- OpenSCAD
- STL import
- 3D printing
- threaded standoff
- tactile orientation features
- detent bumps
- rotate_extrude

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.scad`

_Importance: 5 · Confidence: 1_

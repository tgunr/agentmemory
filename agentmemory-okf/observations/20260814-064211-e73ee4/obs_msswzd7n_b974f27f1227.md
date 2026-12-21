---
type: FileRead
title: GridFinity scoop port reference for OpenSCAD
description: Reference doc on porting the scoop feature from kennetek/gridfinity-rebuilt-openscad into the extended GridFinity fork
resource: agentmemory://observation/obs_msswzd7n_b974f27f1227
tags: ["OpenSCAD", "GridFinity", "parameter threading", "coordinate frame mismatch", "bounding box probe", "difference() cut", "translate and mirror", "scad includes", "fileread"]
timestamp: 2026-08-14T12:19:26.239169+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 8
confidence: 1
---
# Summary

The reference explains that the extended GridFinity fork lacks a scoop parameter, so the feature must be ported from the kennetek/gridfinity-rebuilt-openscad fork. The key trap is a coordinate-frame mismatch: the reference scoop solid extends downward on -Y while the extended cavity sits at positive Z with a +Y front wall, so verbatim placement produces an invisible cut. The documented fix relocates the solid with translate plus mirror inside a wrapper threaded through the cavity parameter chain and verified via bounding-box probes.

## Facts
- Extended fork /Volumes/projects/GridFinity/gridfinity_extended_openscad has NO scoop/tab parameter; grep finds only a stray .bat comment. Source fork kennetek/gridfinity-rebuilt-openscad has scoop in src/core/cutouts.scad (module _compartment_scoop) and tab in src/core/tab.scad.
- Reference local frame for _compartment_scoop([40,40,40],1): bbox X -20..20, Y -20..0, Z -40..-20. Floor at z=0, solid extends downward to -scoop, on the -Y wall.
- Extended basic_cavity builds cavity at positive Z: floor at z=floorht rising to floorht+cavityHeight, centered via cornercopy, front wall on +Y. Verbatim copy lands below/behind cavity causing invisible cut.
- Correct port uses translate([0,0,cavity_floor_z]) plus mirror([0,1,0]) then _compartment_scoop, NOT a hand-derived cylinder cut (hand-derived produced upside-down no-op).
- Ported wrapper module compartment_features(inner_width, inner_depth, cavity_height, cavity_floor_z=0, scoop_percent=0, style_tab=5, place_tab_top_left_only=false).
- Call site inside basic_cavity material-removing difference() passes inner_width=2*wall_inner_corner_center.x, inner_depth=2*wall_inner_corner_center.y, cavity_height=cavityHeight, cavity_floor_z=floorht.
- Parameter threading: gridfinity_cup(scoop_percent=0, style_tab=5, place_tab_top_left_only=false) to partitioned_cavity to basic_cavity to compartment_features.
- Customizer block in gridfinity_sliding_lid.scad: style_tab=5 [0:Full,1:Auto-Left,2:Left,3:Center,4:Right,5:None], place_tab_top_left_only=false, scoop_percent=0 [0:0.1:1].
- Verification: -D CLI override is shadowed by in-file =0 default; must edit value in file, copy project to writable tree, render, compare facet counts (must differ), require Status: NoError, and probe _compartment_scoop bbox to confirm Z>=0 and +Y.
- Pitfalls: 1) -D scoop_percent=1 silently ignored, edit in-file; 2) verbatim geometry at negative Z/-Y yields no cut, use translate+mirror; 3) params after } { in module signature cause parser error and degenerate ~364-facet render; 4) omitting cavity_floor_z gives undefined operation and silently disabled cut; 5) editing /tmp does nothing while OpenSCAD compiles mounted original due to relative includes resolving to file location, push via rsync to pve native fs.

## Concepts
- OpenSCAD
- GridFinity
- parameter threading
- coordinate frame mismatch
- bounding box probe
- difference() cut
- translate and mirror
- scad includes
- rsync deployment

## Files
- `references/gridfinity-scoop-port.md`
- `/Volumes/projects/GridFinity/gridfinity_extended_openscad/gridfinity_sliding_lid.scad`
- `src/core/cutouts.scad`
- `src/core/tab.scad`

_Importance: 8 · Confidence: 1_

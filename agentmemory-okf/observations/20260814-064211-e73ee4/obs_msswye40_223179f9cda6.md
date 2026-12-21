---
type: CommandRun
title: OpenSCAD sliding lid facet comparison
description: Three OpenSCAD renders compared STL facet counts for scoop and tab settings
resource: agentmemory://observation/obs_msswye40_223179f9cda6
tags: ["OpenSCAD", "STL facet count", "parametric SCAD parameters", "Gridfinity sliding lid", "mesh complexity comparison", "Python regex", "commandrun"]
timestamp: 2026-08-14T12:18:40.745975+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 4
confidence: 1
---
# Summary

The agent copied the Gridfinity sliding lid SCAD file to a temporary directory and rendered three variants with OpenSCAD, counting facet-like strings in each STL. The default had 10568 counted facets, scoop_percent = 1 had 10736, and style_tab = 3 had 10520. The results compare how these parameters affect mesh complexity for the sliding lid.

## Facts
- Command ran in /tmp/gfe_test after copying /Volumes/projects/GridFinity/gridfinity_extended_openscad/gridfinity_sliding_lid.scad to /tmp/gfe_test/gridfinity_sliding_lid.scad.
- Default variant used scoop_percent = 0 and style_tab = 5 and rendered to /tmp/stl/C_def.stl; the Python regex count for 'facet' was 10568.
- Scoop-only variant set scoop_percent = 1 with style_tab = 5 and rendered to /tmp/stl/C_scoop.stl; counted 'facet' occurrences were 10736.
- Tab-only variant set style_tab = 3 with scoop_percent = 0 and rendered to /tmp/stl/C_tab.stl; counted 'facet' occurrences were 10520.
- OpenSCAD binary was /opt/homebrew/bin/openscad; tail output reported Facets: 5284 for default, 5368 for scoop, and 5260 for tab; command exit code was 0 with no error.

## Concepts
- OpenSCAD
- STL facet count
- parametric SCAD parameters
- Gridfinity sliding lid
- mesh complexity comparison
- Python regex

## Files
- `/Volumes/projects/GridFinity/gridfinity_extended_openscad/gridfinity_sliding_lid.scad`
- `/tmp/gfe_test/gridfinity_sliding_lid.scad`
- `/tmp/stl/C_def.stl`
- `/tmp/stl/C_scoop.stl`
- `/tmp/stl/C_tab.stl`

_Importance: 4 · Confidence: 1_

---
type: discovery
title: GridFinity "scoop" port implementation details
description: Technical reference for porting scoop geometry to extended OpenSCAD fork
resource: agentmemory://observation/obs_mssw9ed8_0dc541f016e7
tags: ["OpenSCAD geometry", "CSG subtraction", "parameter threading", "variable shadowing", "GridFinity", "discovery"]
timestamp: 2026-08-14T11:59:14.680575+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 7
confidence: 1
---
# Summary

This document records the successful porting of the "scoop" (sloped front wall) feature into the GridFinity OpenSCAD codebase. It details the geometry logic, the parameter threading required, and critical debugging steps regarding variable shadowing and OpenSCAD parser errors.

## Facts
- The extended fork lacked a scoop parameter; implementation required porting from kennetek/gridfinity-rebuilt-openscad.
- Scoop implementation uses a cylinder subtraction in the basic_cavity module.
- Implementation uses a threaded scoop_weight (0 to 1) passed through gridfinity_cup and partitioned_cavity.
- Verification via facet count increase (from ~4936 to ~5096) confirms successful geometry cutting.

## Concepts
- OpenSCAD geometry
- CSG subtraction
- parameter threading
- variable shadowing
- GridFinity

## Files
- `references/gridfinity-scoop-port.md`
- `/Volumes/projects/GridFinity/gridfinity_extended_openscad/gridfinity_sliding_lid.scad`

_Importance: 7 · Confidence: 1_

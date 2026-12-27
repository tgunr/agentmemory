---
type: file_write
title: Write import-extend standoff markdown recipe
description: Added threaded standoff extension recipe to OpenSCAD printable skill references
resource: agentmemory://observation/obs_mtajpg09_3f9a0e16bf83
tags: ["STL mesh centering", "OpenSCAD import and extend", "trimesh", "watertight mesh verification", "file_write"]
timestamp: 2026-08-26T20:27:39.461552+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

A markdown recipe for extending threaded standoff STL files was written to the OpenSCAD skill references directory. It shows how to center the original mesh on its true XY axis using trimesh bounding-box math, then extend the bottom height in OpenSCAD by unioning with a solid cylinder without altering the thread profile. The file was created successfully and verified, with linting skipped for markdown.

## Facts
- File written to /Users/davec/.hermes/skills/software-development/openscad-printable/references/import-extend-standoff.md
- 1254 bytes written, directories created, verified true
- Lint skipped: no linter for .md files
- Recipe documents centering STL on XY bbox center with trimesh, not vertex centroid
- OpenSCAD module unions imported centered STL with a solid cylinder of height EXT=12.7mm and radius BOTTOM_R=17.146mm
- Verification script checks watertightness, single component, and prints height and component count

## Concepts
- STL mesh centering
- OpenSCAD import and extend
- trimesh
- watertight mesh verification

## Files
- `/Users/davec/.hermes/skills/software-development/openscad-printable/references/import-extend-standoff.md`

_Importance: 5 · Confidence: 1_

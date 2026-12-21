---
type: FileRead
title: Loaded parametric threaded standoff OpenSCAD template
description: Skill view of openscad-printable template templates/threaded_standoff.scad
resource: agentmemory://observation/obs_mtajmfqn_2e4120c25c53
tags: ["OpenSCAD", "parametric CAD", "helical thread", "linear_extrude twist", "3D printable standoff", "STL verification", "fileread"]
timestamp: 2026-08-26T20:25:19.150769+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 2
confidence: 1
---
# Summary

A skill view returned the openscad-printable template for a parametric threaded standoff. The file encodes dimensions measured from a source STL and constructs the thread with a twisted linear_extrude polygon. It serves as a reusable generator for printable standoffs with adjustable bottom extension length.

## Facts
- Parametric OpenSCAD generator for a threaded standoff, derived from measuring a source STL; PITCH, MAJ_R and MIN_R match that original thread.
- Constants: $fn = 96; BODY_R = 17.146 mm; BASE_H0 = 20.0 mm; EXT = 12.7 mm bottom extension (1/4 inch = 6.35, 1/2 inch = 12.7); BASE_H = BASE_H0 + EXT = 32.7 mm; THREAD_H = 26.48 mm; MAJ_R = 10.445 mm; MIN_R = 8.381 mm; PITCH = 1.13 mm.
- Thread is built by linear_extrude(height = THREAD_H, twist = 360*turns, convexity = 6, slices = 180) of a 4-point polygon tooth: [MIN_R,0], [MAJ_R,PITCH*0.25], [MIN_R,PITCH*0.5], [MIN_R,PITCH]; turns = THREAD_H / PITCH.
- standoff() unions a body cylinder (h = BASE_H, r = BODY_R), a solid base disc (h = 2.0), a shoulder taper (h = 2.0, r1 = BODY_R, r2 = MIN_R at z = BASE_H - 2.0), and a thread core cylinder (h = THREAD_H, r = MIN_R) plus helix_thread at z = BASE_H.
- Render command: openscad -o out.stl threaded_standoff.scad; verification: python3 verify_printable.py out.stl. The script echoes BASE_H, EXT and total height BASE_H + THREAD_H.

## Concepts
- OpenSCAD
- parametric CAD
- helical thread
- linear_extrude twist
- 3D printable standoff
- STL verification

## Files
- `templates/threaded_standoff.scad`
- `/Users/davec/.hermes/skills/software-development/openscad-printable/templates/threaded_standoff.scad`

_Importance: 2 · Confidence: 1_

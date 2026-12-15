---
type: decision
title: Update User Workflow Preference: Non-destructive CAD
description: Strict rule for SCAD/STL modifications
resource: agentmemory://observation/obs_mtakonqq_29a20dfa53b7
tags: ["non-destructive editing", "CAD workflow", "SCAD", "STL", "file versioning", "decision"]
timestamp: 2026-08-26T20:55:02.447626+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 8
confidence: 1
---
# Summary

The user's permanent rule for CAD tasks was updated to mandate the creation of new file variants instead of overwriting originals. This prevents breaking existing print/slicer configurations tied to specific filenames.

## Facts
- User requires non-destructive file creation for CAD work.
- Modifications to SCAD/STL must result in a new variant file (e.g., part_variant.scad).
- Overwriting original files is prohibited to preserve existing print queues and slicer profiles.

## Concepts
- non-destructive editing
- CAD workflow
- SCAD
- STL
- file versioning

_Importance: 8 · Confidence: 1_

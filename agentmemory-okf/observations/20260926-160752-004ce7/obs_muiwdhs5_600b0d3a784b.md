---
type: subagent
title: Create DXF vector files skill
description: skill_manage create operation for dxf-vector-files
resource: agentmemory://observation/obs_muiwdhs5_600b0d3a784b
tags: ["DXF vector drawings", "ezdxf", "CAD colorization", "non-destructive file variants", "subagent"]
timestamp: 2026-09-26T21:24:08.643180+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

A new skill "dxf-vector-files" was created to guide handling of DXF vector drawings with ezdxf. It includes workflow for detecting DXF files masquerading as images, surveying entity structure, colorizing per-entity by size/position/random palette, previewing as raster on dark backgrounds, and delivering colorized variants without modifying originals. Related to existing OpenSCAD skills.

## Facts
- Skill "dxf-vector-files" created in category software-development, version 1.0.0, author hermes-curator, MIT license
- Tags: dxf, ezdxf, cad, vector, colorize, preview
- Related skills: openscad-printable, openscad-cad
- Skill covers identifying DXF-as-image uploads, ezdxf entity surveying, per-entity true-color recoloring, raster preview via MatplotlibBackend, and non-destructive colorized variant output
- Operation result: success=true, operations_applied=1

## Concepts
- DXF vector drawings
- ezdxf
- CAD colorization
- non-destructive file variants

## Files
- `skill:dxf-vector-files`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Parsed Multiboard 3MF model objects and vertex bounds
description: Extracted archive and analyzed 3D/3dmodel.model XML for object sizes and vertex counts
resource: agentmemory://observation/obs_mupokfn8_b5061ddf6768
tags: ["3MF file format", "XML namespace parsing", "3D vertex bounding box", "ElementTree", "Multiboard", "commandrun"]
timestamp: 2026-10-01T15:19:58.768760+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A terminal command extracted a Multiboard 3MF archive and parsed its model XML to compute per-object vertex bounding boxes and counts. The analysis revealed two populated mesh objects (710,948 and 12,636 vertices) plus four empty placeholder objects. The command triggered security flags for nested shell execution and recursive deletion but was auto-approved and completed successfully with exit code 0.

## Facts
- Command unzipped /Volumes/projects/3D/Multiboard/Multiboard.3mf into /tmp/mbmain
- Parsed 3D/3dmodel.model using xml.etree.ElementTree with the 3D manufacturing core namespace
- Found 6 objects total; object 1 has size [200.0, 200.0, 12.6], min [-100.0, -100.0, -0.0], 710948 vertices
- Object 2 has size [32.32, 32.32, 12.6], min [-12.5, -12.5, -0.0], 12636 vertices
- Objects 3 through 6 report zero vertices with sentinel min/max values, indicating empty placeholder objects
- Security scan flagged HIGH risk for unresolved nested executable body and recursive delete; command was auto-approved by smart approval

## Concepts
- 3MF file format
- XML namespace parsing
- 3D vertex bounding box
- ElementTree
- Multiboard

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard.3mf`
- `/tmp/mbmain/3D/3dmodel.model`

_Importance: 4 · Confidence: 1_

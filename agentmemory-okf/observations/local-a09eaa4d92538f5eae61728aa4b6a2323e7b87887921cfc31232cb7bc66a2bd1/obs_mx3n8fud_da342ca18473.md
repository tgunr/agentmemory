---
type: discovery
title: Skill Discovery: 3D Printing
description: View details for the 3d-printing skill documentation
resource: agentmemory://observation/obs_mx3n8fud_da342ca18473
tags: ["G-code recovery", "print clearance", "slicer tuning", "PrusaSlicer layer markers", "3D printing", "discovery"]
timestamp: 2026-11-30T19:10:50.677748+00:00
source: agentmemory
session_id: local-a09eaa4d92538f5eae61728aa4b6a2323e7b87887921cfc31232cb7bc66a2bd1
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the '3d-printing' skill. This provides critical procedures for G-code surgery, part clearance calculations, and specific warnings about PrusaSlicer marker formats to avoid file corruption.

## Facts
- The 3d-printing skill covers G-code recovery, fit/clearance, measuring models, and slicer verification.
- G-code recovery is handled via `scripts/gcode_resume.py` which cuts files at a specific Z height and removes startup routines like G28/probing.
- PrusaSlicer uses two different layer-marker formats: Legacy (`;LAYER:N`) and 2.9+/XL (`;LAYER_CHANGE` with `;Z:<height>`).
- Related skills include `vectric-cam`.

## Concepts
- G-code recovery
- print clearance
- slicer tuning
- PrusaSlicer layer markers
- 3D printing

## Files
- `scripts/gcode_resume.py`
- `~/hermes-knowledge/scripts/gcode_resume.py`
- `references/gcode-resume.md`
- `references/prusaslicer-cli.md`
- `references/prusaslicer-gui.md`

_Importance: 5 · Confidence: 1_

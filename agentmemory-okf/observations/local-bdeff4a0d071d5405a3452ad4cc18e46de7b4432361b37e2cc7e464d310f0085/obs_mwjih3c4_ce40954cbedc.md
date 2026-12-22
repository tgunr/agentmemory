---
type: discovery
title: Viewed 3d-printing skill referencing PrusaSlicer CLI
description: skill_view on references/prusaslicer-cli.md returned PrusaSlicer command-line reference
resource: agentmemory://observation/obs_mwjih3c4_ce40954cbedc
tags: ["PrusaSlicer CLI", "3D printing", ".3mf embedded config", "headless slicing", "discovery"]
timestamp: 2026-11-16T17:02:12.767598+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

The agent viewed the 3d-printing skill document, which documents using PrusaSlicer from the command line for read operations and geometry transforms. Key takeaways: use --info to inspect models before analysis, --cut for headless cutting, avoid named preset resolution on 3.x installs (use embedded .3mf config or --save/--load JSON instead), and never report a slice as done unless gcode was actually produced.

## Facts
- Skill name: 3d-printing; file: references/prusaslicer-cli.md
- macOS binary pattern: /Applications/PrusaSlicer-*-alpha14.app/Contents/MacOS/PrusaSlicer
- --info MODEL.3mf prints per-object size, min/max, facets, manifold status, volume, parts
- --cut N --export-3mf --output CUT.3mf MODEL.3mf cuts a model headlessly; verify output with --info
- --printer-profile/--print-profile/--material-profile resolve only classic .ini names; PrusaSlicer 3.x dev uses YAML variant bundles and named lookup fails
- Reliable config sources: embedded .3mf Metadata/PrusaSlicer3_project_json, --save/--load JSON, --datadir with matching profile names
- Embedded config values can be scalars, {is_percent, value} objects, or per-extruder lists (5 entries on XL 5T)

## Concepts
- PrusaSlicer CLI
- 3D printing
- .3mf embedded config
- headless slicing

## Files
- `references/prusaslicer-cli.md`

_Importance: 5 · Confidence: 1_

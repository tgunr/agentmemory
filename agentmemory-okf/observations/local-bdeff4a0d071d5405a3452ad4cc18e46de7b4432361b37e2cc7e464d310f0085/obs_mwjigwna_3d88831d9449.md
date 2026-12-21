---
type: file_write
title: Wrote PrusaSlicer CLI reference doc for 3d-printing skill
description: Headless model inspection, cutting, and preset pitfalls
resource: agentmemory://observation/obs_mwjigwna_3d88831d9449
tags: ["PrusaSlicer CLI", "headless slicing", "manifold geometry check", "--info flag", "--cut flag", "embedded project config", "PrusaSlicer3_project.json", "YAML variant bundles", "file_write"]
timestamp: 2026-11-16T17:02:04.094521+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 6
confidence: 1
---
# Summary

Authored a reference document for the "3d-printing" skill covering PrusaSlicer's headless CLI: verified --info inspection (manifold checks, dimensions), the --cut workflow with validation requirement, and the practical failure of --printer-profile/--print-profile/--material-profile on 3.x dev builds. It documents reading embedded settings from Metadata/PrusaSlicer3_project.json and encodes the honesty rule that a slice must never be reported as done without gcode output.

## Facts
- Created references/prusaslicer-cli.md in skill "3d-printing" documenting PrusaSlicer command-line workflows.
- macOS binary path: /Applications/PrusaSlicer-*-alpha14.app/Contents/MacOS/PrusaSlicer (version dirs differ per install).
- --info MODEL.3mf prints per-object size_x/y/z, min_/max_, number_of_facets, manifold yes/no, volume, number_of_parts; no preset required; also works on multi-object project .3mf files.
- --info is used to confirm object identity/size, catch non-manifold geometry (manifold = no or red warning row) before volume/interference analysis, and reconcile GUI-panel numbers with the file.
- --cut N is documented as a flag (verified as advertised in --help, first thing to try); verify cut output with --info rather than assuming which half was kept; preferred over GUI Cut dialog where Qt spin box focus is unreliable and `type` is approval-gated.
- --printer-profile/--print-profile/--material-profile resolve only classic .ini preset names; on PrusaSlicer 3.x dev installs presets are YAML variant bundles under ~/Library/Application Support/PrusaSlicer3-dev/presets/{local,user}/<repo>/, so all name forms failed with "Printer profile 'X' wasn't found."
- Reliable config sources in order: project .3mf embedded config, JSON exported with --save from a configured GUI session then loaded via --load, or --datadir plus matching profile names from that datadir only.
- Embedded config path: Metadata/PrusaSlicer3_project.json, read via unzip -p FILE.3mf; settings at config_containers[0].configuration.{print,toolprint,printer,filament}_settings.
- Config values are scalars, {is_percent, value} objects, or per-extruder lists (5 entries on XL 5T); a .3mf saved for a 0.4 mm nozzle retains 0.4 mm values even after 0.6 mm nozzles are fitted — compare against the printer profile in the scene.
- Rule stated in doc: never report a slice as done unless gcode was produced; if profile resolution fails, say the slice did not run and nothing was written.
- Skill write succeeded: 1 operation applied.

## Concepts
- PrusaSlicer CLI
- headless slicing
- manifold geometry check
- --info flag
- --cut flag
- embedded project config
- PrusaSlicer3_project.json
- YAML variant bundles
- 3D printing
- skill reference documentation

## Files
- `references/prusaslicer-cli.md`

_Importance: 6 · Confidence: 1_

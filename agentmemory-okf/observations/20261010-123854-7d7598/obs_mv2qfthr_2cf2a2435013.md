---
type: CommandRun
title: Exported PrusaSlicer 3.0.0-alpha12 config schema and inspected support_material
description: Headless schema export succeeded; bed model path errors logged
resource: agentmemory://observation/obs_mv2qfthr_2cf2a2435013
tags: ["PrusaSlicer CLI config schema", "support_material enum", "3D printing slicer settings", "JSON schema inspection", "commandrun"]
timestamp: 2026-10-10T18:33:22.956843+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

The PrusaSlicer CLI was used headlessly to export the full configuration schema to /tmp/ps_schema.json, then a Python script scanned it for "support_material" definitions. This revealed the exact enum values and override scope for support settings (useful for programmatically setting support mode), while the run logged non-fatal errors about a missing bed model STL.

## Facts
- Binary used: /Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer with --no-single-instance --export-config-schema /tmp/ps_schema.json
- Schema export exit_code 0; errors logged: couldn't open /presets/prusa-research-fff/PrusaResearch/assets/coreone_bed.stl, BedGeometry unable to load bed model
- support_material is type Enum with enum_values ["none", "enforcers_only", "everywhere"], location "Print", overrides_in ["Object"], default value "enforcers_only"
- support_material_angle is Float, min 0.0, max 359.0, location "Print", overrides_in ["Tool", "Object"], value 0.0
- support_material_bottom_contact_distance is Float, overrides_in ["Tool","Object"], value 0.0
- support_material_bottom_interface_layers is Int, min -1.0, overrides_in ["Tool","Object"], value -1
- staggered_inner_seams is Bool, location "Print", overrides_in ["Object"], default false; standby_temperature_delta Int min -1500.0 max 1500.0 default -5
- Preset bundle vendor dir: /Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/local/prusa-research-fff/PrusaResearch

## Concepts
- PrusaSlicer CLI config schema
- support_material enum
- 3D printing slicer settings
- JSON schema inspection

## Files
- `/Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer`
- `/tmp/ps_schema.json`
- `/presets/prusa-research-fff/PrusaResearch/assets/coreone_bed.stl`

_Importance: 5 · Confidence: 1_

---
type: decision
title: Created equipment-maintenance skill
description: New CNC/CAM capability for hardware service and disassembly procedures
resource: agentmemory://observation/obs_mwnd7xl8_534e0d443da6
tags: ["CNC maintenance", "hardware disassembly", "vendor documentation retrieval", "equipment-maintenance", "decision"]
timestamp: 2026-11-19T09:46:12.041374+00:00
source: agentmemory
session_id: local-9086060240d8a6c2ea24f922ba6710d50b39561ac4a77fb0605228ca72e7552e
importance: 7
confidence: 1
---
# Summary

The agent initialized a new specialized skill for managing hardware maintenance and service for CNC, laser, and 3D printing equipment. This includes a standardized methodology for extracting disassembly instructions from vendor documentation to ensure safe and accurate hardware servicing.

## Facts
- New skill 'equipment-maintenance' added to 'cnc-cam' category.
- Skill defines strict procedure: prioritize vendor support/FAQ over forums, use specific search operators, and prioritize disassembly order.
- Includes specific technical instructions for handling fasteners, avoiding prying-based force, and handling laser/CNC hardware safety (unplugging).
- Created reference file 'references/xtool-p3.md' to support the skill.
- Patched 'print-cut-registration' skill as part of the operation.

## Concepts
- CNC maintenance
- hardware disassembly
- vendor documentation retrieval
- equipment-maintenance

## Files
- `references/xtool-p3.md`

_Importance: 7 · Confidence: 1_

---
type: CommandRun
title: ISO axis validation probe test passes
description: probe_iso.py verifies crash recovery and axis enumeration
resource: agentmemory://observation/obs_muqj42yq_ef18f960004e
tags: ["ISO axis validation", "crash recovery testing", "probe_iso.py", "commandrun"]
timestamp: 2026-10-02T05:35:03.936812+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 5
confidence: 1
---
# Summary

A terminal command executed probe_iso.py to validate ISO axis handling and crash recovery. The probe confirmed that a crash leaves the file unchanged, produces no temporary litter, and keeps JSON valid. It also verified case-insensitive axis matching for process and geometry-kind, while MachineContext correctly returns a 400 error listing valid axes.

## Facts
- Ran probe_iso.py with PYTHONPATH=/Users/davec/Desktop/DXF/imgtagplus-fork
- Crash raised as expected; file unchanged after crash: True; no tmp litter: True; json valid: True
- Axes 'PROCESS' and 'Process' return 200 with axes=['process']
- Axes 'geometry-kind' and 'geometry kind' return 200 with axes=['process', 'geometry_kind']
- Axis 'MachineContext' returns 400: unknown axis 'MachineContext'; expected one of process, geometry_kind, material_family, machine_context, output_intent
- Exit code 0

## Concepts
- ISO axis validation
- crash recovery testing
- probe_iso.py

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_iso.py`

_Importance: 5 · Confidence: 1_

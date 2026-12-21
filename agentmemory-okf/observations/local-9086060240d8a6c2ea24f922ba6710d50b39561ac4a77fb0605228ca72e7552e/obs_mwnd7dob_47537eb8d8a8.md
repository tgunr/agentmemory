---
type: Observation
title: Skill print-cut-registration retrieved via skill_view
description: Tool returned full skill documentation for aligning print to laser/CNC cut
resource: agentmemory://observation/obs_mwnd7dob_47537eb8d8a8
tags: ["print-cut registration", "laser cutting", "UV printing", "hybrid fabrication", "fixture-based alignment", "observation"]
timestamp: 2026-11-19T09:45:46.232596+00:00
source: agentmemory
session_id: local-9086060240d8a6c2ea24f922ba6710d50b39561ac4a77fb0605228ca72e7552e
importance: 3
confidence: 1
---
# Summary

The agent viewed the print-cut-registration skill, which defines when print-to-cut alignment matters and what it actually protects. It argues that cuts partitioning a single printed sheet are self-registering, so camera alignment is usually unnecessary; instead it prescribes a fixture-based workflow with bleed, fixed border sizing, controlled cut order, and a shared corner-stop jig between printer and laser.

## Facts
- Skill name: print-cut-registration; description: Use when aligning a print to a laser or CNC cut
- Tags: laser, uv-print, registration, alignment, hybrid-fabrication; related skills: project-cnc, vectric-cam, product-research
- Version 1.0.0, author Hermes Agent, license MIT, platforms linux/macos/windows
- Governing rule: cuts in the same sheet are self-registering; adjacent pieces reassemble into a continuous image despite shift/rotation
- Registration protects, ranked: outer perimeter, absolute scale, unit-to-unit repeatability, design-driven cuts (~1 mm tolerance)
- Procedure: overprint image and white underlay with 3–5 mm bleed; fix cut rectangle to one known size; cut outer rectangle last after interior paths; use a shared corner-stop jig (L plus one fence) on both printer and laser

## Concepts
- print-cut registration
- laser cutting
- UV printing
- hybrid fabrication
- fixture-based alignment

_Importance: 3 · Confidence: 1_

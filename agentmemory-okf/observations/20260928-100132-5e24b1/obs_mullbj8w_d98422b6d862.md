---
type: Observation
title: Memory add failed: SCAD/STL non-destructive preference exceeds capacity
description: Memory write rejected at 1,241/1,375 chars; consolidation required before retry.
resource: agentmemory://observation/obs_mullbj8w_d98422b6d862
tags: ["memory consolidation", "SCAD/STL 3D printing", "PrusaSlicer", "non-destructive file variants", "Hermes agent memory", "observation"]
timestamp: 2026-09-28T18:37:59.983107+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

A memory entry requesting non-destructive SCAD/STL variant handling was rejected because the memory store is near capacity. The agent must consolidate existing entries with replace or remove operations before retrying the add.

## Facts
- Memory add for a non-destructive SCAD/STL variant workflow failed: 1,241/1,375 chars used, and a 225-char entry would exceed the limit.
- User prefers creating new variant files such as part_variant.scad instead of overwriting existing SCAD/STL files because print queue and slicer profiles are tied to old filenames.
- Current memory entries cover skill naming conventions, PrusaSlicer 3D printing workflow, user davec on macOS, Hermes multi-gateway topology, the Abacus project path, slash-command usage, UI taste, and a git branch rule for ~/.hermes/hermes-agent.
- Consolidation requires replace or remove operations before retrying the add in the same turn.

## Concepts
- memory consolidation
- SCAD/STL 3D printing
- PrusaSlicer
- non-destructive file variants
- Hermes agent memory

## Files
- `/Volumes/AI/Abacus`
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_

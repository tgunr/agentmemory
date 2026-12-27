---
type: Error
title: Memory replace action failed: missing required content field
description: Attempted to update user preference in memory store via memory tool
resource: agentmemory://observation/obs_mtakoi26_59c937b360c9
tags: ["memory tool replace action", "non-destructive CAD file creation", "SCAD variant files", "error"]
timestamp: 2026-08-26T20:54:55.083897+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 4
confidence: 1
---
# Summary

The memory tool's replace action returned an error because a required content field was missing. The user had attempted to replace a parked-session-behavior instruction with a permanent preference for non-destructive CAD file creation, requiring new variant files instead of overwriting originals to preserve linked print queue and slicer profiles.

## Facts
- Tool: memory, action: replace
- Error returned: content is required for 'replace' action; success: false
- Intended new_text: User preference - non-destructive file creation; when modifying existing SCAD/STL, always create a new variant file (part_variant.scad) rather than overwriting the original
- User keeps print queue/slicer profiles tied to old filenames
- Permanent CAD rule: You should have made a new scad file, I want to keep the old one
- Intended old_text target: Behavioral: no instruction→parked-ack only, no fabrication/filler loops. Skill: parked-session-behavior.

## Concepts
- memory tool replace action
- non-destructive CAD file creation
- SCAD variant files

## Files
- `memory`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Verified epoxy project layout and registry paths
description: Terminal check confirmed scaffolding structure and project locations
resource: agentmemory://observation/obs_mtd78us5_4ab5d7766ec5
tags: ["project directory layout", "registry path validation", "CRV file", "epoxy casting projects", "commandrun"]
timestamp: 2026-08-28T17:02:08.595058+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 2
confidence: 1
---
# Summary

A terminal check confirmed the epoxy workspace organization and validated that the registry paths match the filesystem. The key artifact is the Texas 3 Color .crv file located correctly under its project directory, and all registered projects resolve to the expected parent and path.

## Facts
- /Volumes/projects/epoxy contains only scaffolding directories and a projects/ folder, with no real subprojects directly under the root.
- The epoxy root includes AGENTS.md and directories casts, design, materials, molds, notes, photos, and projects.
- /Volumes/projects/epoxy/projects contains mold-design, self-leveling-bed, and Texas 3 Color.
- /Volumes/projects/epoxy/projects/Texas 3 Color/Texas 3 Color_1.crv exists and is 17,258,496 bytes, dated Nov 27 2023.
- The projects registry reports all three projects with parent epoxy and paths /Volumes/projects/epoxy/projects/self-leveling-bed, /Volumes/projects/epoxy/projects/Texas 3 Color, and /Volumes/projects/epoxy/projects/mold-design.

## Concepts
- project directory layout
- registry path validation
- CRV file
- epoxy casting projects

## Files
- `/Volumes/projects/epoxy`
- `/Volumes/projects/epoxy/projects`
- `/Volumes/projects/epoxy/projects/mold-design`
- `/Volumes/projects/epoxy/projects/self-leveling-bed`
- `/Volumes/projects/epoxy/projects/Texas 3 Color`
- `/Volumes/projects/epoxy/projects/Texas 3 Color/Texas 3 Color_1.crv`

_Importance: 2 · Confidence: 1_

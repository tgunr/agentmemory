---
type: discovery
title: Inventoried epoxy project directories for AGENTS.md presence
description: Ran ls over /Volumes/projects/epoxy/{self-leveling-bed,Texas 3 Color,mold-design}
resource: agentmemory://observation/obs_mtd6lavw_aa80785de072
tags: ["project inventory", "AGENTS.md", "directory structure", "discovery"]
timestamp: 2026-08-28T16:43:49.720661+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 4
confidence: 1
---
# Summary

Listed three project directories under /Volumes/projects/epoxy/ to check for AGENTS.md and notes/brief.md marker files. Only mold-design has both context files; self-leveling-bed is an unmarked Python project, and Texas 3 Color is just a single CNC file. This establishes which projects carry agent documentation.

## Facts
- self-leveling-bed is a Python project (.git, pyproject.toml, design/, docs/, tests/, simulations/, scripts/) with no AGENTS.md and no notes/brief.md
- Texas 3 Color contains only a single CNC file (Texas 3 Color_1.crv, ~17MB) with no AGENTS.md or notes/brief.md
- mold-design contains AGENTS.md and notes/brief.md, plus design/, notes/, output/, toolpaths/, and mold_design.html

## Concepts
- project inventory
- AGENTS.md
- directory structure

## Files
- `/Volumes/projects/epoxy/self-leveling-bed`
- `/Volumes/projects/epoxy/Texas 3 Color`
- `/Volumes/projects/epoxy/mold-design`

_Importance: 4 · Confidence: 1_

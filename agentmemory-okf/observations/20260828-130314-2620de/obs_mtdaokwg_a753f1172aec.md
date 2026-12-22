---
type: FileRead
title: Read epoxy project AGENTS instructions
description: Project scaffolding and global epoxy knowledge-base workflow
resource: agentmemory://observation/obs_mtdaokwg_a753f1172aec
tags: ["epoxy resin", "project scaffolding", "global knowledge base", "skill integration", "problem remedy logging", "fileread"]
timestamp: 2026-08-28T18:38:21.133596+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

The agent read the epoxy project guide to understand workspace structure and operating rules. The key workflow is to consult the brief, track subprojects under projects/, and log or look up epoxy problems in the global problems-remedies knowledge base using the problem-remedy-kb skill.

## Facts
- Project epoxy covers epoxy and resin work including river tables, casts, coatings, and moldmaking.
- Quick start: read notes/brief.md for current specs and decisions, then run python3 ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py show epoxy for project state.
- Workspace layout includes notes/ for parent brief and session notes and projects/ for real subprojects.
- Listed subprojects are self-leveling-bed/ as a git repo, Texas 3 Color/ containing Texas 3 Color_1.crv for Vectric VCarve, and mold-design/ containing mold_design.html for a cylindrical epoxy mold.
- Epoxy problems and remedies are stored globally in /Volumes/projects/knowledge-base/PROBLEMS-REMEDIES.md, not fragmented in this project.
- Use skill problem-remedy-kb to add entries when a problem and remedy are found and to query symptoms; epoxy-specific entries use category tag [Epoxy].
- Linked skills include problem-remedy-kb, diy, uv-printing and uv-printer-tooling, and cnc-cam or vectric-cam for CNC toolpaths for molds and river-table channels.
- Recent sessions are checked via projects.yaml using the same projects.py show epoxy command.

## Concepts
- epoxy resin
- project scaffolding
- global knowledge base
- skill integration
- problem remedy logging

## Files
- `/Volumes/projects/epoxy/AGENTS.md`
- `/Volumes/projects/knowledge-base/PROBLEMS-REMEDIES.md`

_Importance: 3 · Confidence: 1_

---
type: discovery
title: skill-library-maintenance skill definition retrieved
description: skill_view tool returned full SKILL.md content for curation meta-skill
resource: agentmemory://observation/obs_mudzc7uq_e3a2e293d1f4
tags: ["skill library maintenance", "class-level skills", "protected skills", "skill curation", "meta-task", "discovery"]
timestamp: 2026-09-23T10:48:17.088139+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 7
confidence: 1
---
# Summary

The skill_view tool returned the complete definition of skill-library-maintenance, a meta-skill that governs class-level skill library curation. It establishes triggers for curation, a strict four-step preference order for making updates, signals that warrant action, and categories of protected skills that are off-limits. This defines the architectural boundary for how the agent maintains its own skill library.

## Facts
- Skill name: skill-library-maintenance, category: rare
- Description: Curate class-level skills; never edit protected ones
- Deliverable is skill/memory changes, not user-facing work; only memory and skill-management tools are available
- Decision procedure preference order: update curator-managed skill → update umbrella → add support file under umbrella → create new class-level umbrella
- Supported support files: references/<topic>.md, templates/<name>.<ext>, scripts/<name>.<ext>
- Protected skills never edited: bundled, hub-installed, external_dirs, pinned, user-owned

## Concepts
- skill library maintenance
- class-level skills
- protected skills
- skill curation
- meta-task

_Importance: 7 · Confidence: 1_

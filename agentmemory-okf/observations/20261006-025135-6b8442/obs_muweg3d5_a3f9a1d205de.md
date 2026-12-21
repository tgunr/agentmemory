---
type: CommandRun
title: Skill library maintenance skill definition retrieved
description: skill_view tool returned content for skill-library-maintenance
resource: agentmemory://observation/obs_muweg3d5_a3f9a1d205de
tags: ["skill library maintenance", "class-level skills", "protected skills", "SKILL.md body", "user-preference embedding", "commandrun"]
timestamp: 2026-10-06T08:11:03.301875+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full definition of the skill-library-maintenance skill, which governs how to curate class-level skills in the skill library. The content outlines a meta-task for reviewing conversations and updating the skill library, with a protected-skills list that prevents editing bundled, hub-installed, externally owned, pinned, or user-owned skills. The skill emphasizes class-level organization over session-level entries and defines when user preferences should be embedded in SKILL.md versus memory.

## Facts
- Skill name: skill-library-maintenance
- Description: Curate class-level skills; never edit protected ones
- Category: rare
- Protected skills that must not be edited include: bundled skills, hub-installed skills, skills in skills.external_dirs, pinned skills, and user-owned skills
- Decision procedure preference order: update curator-managed loaded skill, update existing umbrella, add support file under umbrella (references/templates/scripts), create new class-level umbrella
- User style/tone/format/workflow corrections are first-class skill signals that belong in SKILL.md body, not just memory
- Skill deliverable is skill/memory changes, not user-facing work; only memory and skill-management tools are available

## Concepts
- skill library maintenance
- class-level skills
- protected skills
- SKILL.md body
- user-preference embedding

## Files
- `skill-library-maintenance`
- `SKILL.md`
- `references/`
- `templates/`
- `scripts/`

_Importance: 5 · Confidence: 1_

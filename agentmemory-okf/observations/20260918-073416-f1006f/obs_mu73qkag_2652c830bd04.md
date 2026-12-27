---
type: Search
title: Retrieved skill-library-maintenance skill definition
description: Tool skill_view for rare/skill-library-maintenance
resource: agentmemory://observation/obs_mu73qkag_2652c830bd04
tags: ["skill library maintenance", "class-level skills", "protected skills", "curator-managed skills", "skill curation", "search"]
timestamp: 2026-09-18T15:17:01.622288+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

Viewed the rare/skill-library-maintenance skill via skill_view. It defines rules for curating class-level skills, including protected skill categories that cannot be edited, a preference-ordered decision procedure for updates, and signals that warrant skill changes such as user corrections or new techniques. This matters because it governs how the agent maintains its own skill library and which skills are off-limits for modification.

## Facts
- Skill name: skill-library-maintenance, category: rare, description: "Curate class-level skills; never edit protected ones."
- It is a META task whose deliverable is skill/memory changes, not user-facing work; only memory and skill-management tools are available at runtime.
- Core principle: shape library as class-level skills with SKILL.md and references/ directory; avoid narrow one-session skill names like fix-x-today.
- Decision preference order: 1) update loaded curator-managed skill, 2) update existing umbrella skill, 3) add support file (references/, templates/, scripts/), 4) create new class-level umbrella skill only if no existing skill covers the class.
- Protected skills that must not be edited: bundled skills, hub-installed skills (metadata.source.repository points to 3rd-party repo), skills.external_dirs, PINNED skills, and user-owned skills.
- User style/format/workflow preferences belong in SKILL.md body, not only memory; skills capture how to do a class of task for this user.
- Output content was truncated after listing protected skills.

## Concepts
- skill library maintenance
- class-level skills
- protected skills
- curator-managed skills
- skill curation

## Files
- `rare/skill-library-maintenance`

_Importance: 4 · Confidence: 1_

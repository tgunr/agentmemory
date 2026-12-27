---
type: FileRead
title: Viewed skill-library-maintenance skill
description: Skill curation meta-task: curate class-level skills, never edit protected ones
resource: agentmemory://observation/obs_muctg56i_63bfa8ca9fda
tags: ["skill curation", "class-level skills", "protected skills", "umbrella skill", "memory vs skill ownership", "fileread"]
timestamp: 2026-09-22T15:15:36.376776+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 6
confidence: 1
---
# Summary

Viewed the skill-library-maintenance skill, which defines a meta-task for curating class-level skills after a session. It specifies a four-step decision procedure (prefer updating loaded/curator-managed skills, then existing umbrellas, then adding support files, then creating new umbrellas), lists signals that warrant action, requires user preferences in SKILL.md body, and enumerates protected skill categories that must never be edited. The output was truncated before the full protected-skills list and any remaining sections.

## Facts
- Skill name: skill-library-maintenance, category: rare, description: "Curate class-level skills; never edit protected ones."
- Trigger: review a conversation and update skill library; also proactive after user corrections, new techniques, workflow fixes.
- Core principle: shape library as CLASS-LEVEL skills with rich SKILL.md plus references/ directory; never emit narrow one-session-one-skill entries.
- Decision procedure preference order: (1) update a currently-loaded curator-managed skill if it covers the territory; (2) update an existing umbrella via skills_list + skill_view; (3) add a support file under an existing umbrella (references/, templates/, scripts/ with pointer in SKILL.md); (4) create a new class-level umbrella only when none exists.
- Signals warranting action: user corrected style/tone/format/verbosity; user corrected workflow/approach; non-trivial technique/fix/workaround emerged; loaded skill turned out wrong/missing/outdated.
- User preferences belong in SKILL.md body, not only memory; memory captures who user is and ops state, skills capture how to do the task class for this user.
- Protected (do not edit): bundled (e.g. hermes-agent), hub-installed (metadata.source.repository remote), external_dirs, pinned (hermes curator pin), user-owned.
- Only memory and skill-management tools are available during this meta task; other tool calls denied at runtime.

## Concepts
- skill curation
- class-level skills
- protected skills
- umbrella skill
- memory vs skill ownership

## Files
- `skill-library-maintenance/SKILL.md`

_Importance: 6 · Confidence: 1_

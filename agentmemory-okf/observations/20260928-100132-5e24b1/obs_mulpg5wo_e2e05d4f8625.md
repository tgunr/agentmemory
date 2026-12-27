---
type: Observation
title: Loaded skill-library-maintenance skill definition
description: skill_view returned the maintenance skill for class-level skill/memory curation.
resource: agentmemory://observation/obs_mulpg5wo_e2e05d4f8625
tags: ["skill library maintenance", "class-level skills", "protected skills", "SKILL.md curation", "meta task", "observation"]
timestamp: 2026-09-28T20:33:34.437259+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

The agent viewed the skill-library-maintenance skill to understand how to curate skills after a session. It defines a meta workflow for class-level skill updates, strict protection for non-curator-owned skills, and preference embedding in SKILL.md. The output was truncated near the user-owned skills section, so some details remain unseen.

## Facts
- Skill name: skill-library-maintenance; description: "Curate class-level skills; never edit protected ones."; category: rare; tags and related_skills empty.
- The skill is a META task: deliverable is skill/memory changes, not user-facing work; only memory and skill-management tools are available, and other tool calls are denied at runtime.
- Core principle: library should be shaped as class-level skills with rich SKILL.md and references/ for session-specific detail; avoid narrow one-session-one-skill entries such as fix-x-today or debug-y-2026-08-12.
- Decision procedure preference order: update a currently-loaded curator-managed skill; update an existing umbrella via skills_list and skill_view; add support files under references/, templates/, or scripts/ with a one-line SKILL.md pointer; create a new class-level umbrella only when no existing skill covers the class.
- Warranted-action signals include user corrections to style/tone/format/verbosity, workflow/approach corrections, new techniques/fixes/workarounds/tool-usage patterns, and discovering a loaded skill was wrong/missing a step/outdated.
- User preferences belong in the governing skill SKILL.md body, not only memory; memory captures who the user is and current operational state, while skills capture how to do this class of task for this user.
- Protected skills must not be edited: bundled skills, hub-installed skills with metadata.source.repository pointing to a third-party GitHub/remote repo, skills in skills.external_dirs, pinned skills blocked even from content updates, and user-owned skills (text truncated here).
- The tool output was truncated after "USER-OWNED ski", so additional protected-skill or later rules may be missing.

## Concepts
- skill library maintenance
- class-level skills
- protected skills
- SKILL.md curation
- meta task

_Importance: 3 · Confidence: 1_

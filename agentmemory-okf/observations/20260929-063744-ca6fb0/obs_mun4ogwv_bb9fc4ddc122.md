---
type: FileRead
title: Viewed skill-library-maintenance skill
description: Meta-skill for curating class-level skills; protected skills off-limits
resource: agentmemory://observation/obs_mun4ogwv_bb9fc4ddc122
tags: ["skill library maintenance", "class-level skills", "protected skills", "curator-managed skills", "skill curation", "fileread"]
timestamp: 2026-09-29T20:27:42.355236+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 7
confidence: 1
---
# Summary

The skill_view call returned the full skill-library-maintenance skill definition, which governs how to curate class-level skills. It establishes a four-step decision procedure, lists signals that warrant action, mandates embedding user preferences in SKILL.md bodies, and enumerates protected skill categories that must never be edited. The output was truncated before the end of the protected-skills section.

## Facts
- Skill name: skill-library-maintenance, category: rare, description: "Curate class-level skills; never edit protected ones."
- Trigger: review conversation and update skill library; self-improvement review; end-of-session curation; proactive after user correction, new technique, or workflow fix.
- Core principle: class-level skills with rich SKILL.md plus references/ directory; never emit narrow one-session-one-skill entries.
- Decision procedure order: 1) update currently-loaded curator-managed skill, 2) update existing umbrella via skills_list + skill_view, 3) add support file under umbrella (references/, templates/, scripts/), 4) create new class-level umbrella only when none covers the class.
- Signals warranting action: user corrected style/tone/format/verbosity; user corrected workflow/approach/sequence; non-trivial technique/fix/workaround/debugging path/tool pattern emerged; loaded skill turned out wrong/missing/outdated.
- User-preference embedding: style/format/workflow preferences belong in SKILL.md body, not only memory.
- Protected skills (do not edit): bundled, hub-installed (metadata.source.repository), external_dirs, pinned (hermes curator pin), user-owned.
- Only memory and skill-management tools available; other tool calls denied at runtime.
- Content was truncated in the tool output.

## Concepts
- skill library maintenance
- class-level skills
- protected skills
- curator-managed skills
- skill curation

## Files
- `skill-library-maintenance`

_Importance: 7 · Confidence: 1_

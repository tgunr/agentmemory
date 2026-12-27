---
type: FileRead
title: Viewed skill-library-maintenance skill
description: Curate class-level skills; never edit protected ones.
resource: agentmemory://observation/obs_muny3lcp_3f54d948b22f
tags: ["skill curation", "class-level skills", "protected skills", "skill library maintenance", "fileread"]
timestamp: 2026-09-30T10:11:16.822212+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Viewed the skill-library-maintenance skill to understand the curation decision procedure, protected-skill rules, and action signals. The skill defines a class-level (not session-level) curation workflow with a four-step preference-ordered decision procedure and an explicit list of protected skill categories that must never be edited.

## Facts
- Skill name: skill-library-maintenance, category: rare
- Core principle: shape library as class-level skills with rich SKILL.md plus references/ directory; avoid narrow one-session-one-skill entries
- Decision procedure preference order: 1) update currently-loaded curator-managed skill, 2) update existing umbrella via skills_list + skill_view, 3) add support file (references/templates/scripts) under existing umbrella, 4) create new class-level umbrella only when none covers the class
- Protected skills (do not edit): bundled, hub-installed (metadata.source.repository pointing to 3rd-party remote), external_dirs, pinned (hermes curator pin), user-owned
- Action signals: user correction of style/tone/format/verbosity/workflow; non-trivial technique/fix/workaround/debugging path; loaded skill turned out wrong/missing step/outdated
- User-preference embedding: style/format/workflow preferences belong in SKILL.md body, not only memory
- Only memory and skill-management tools available during meta task; other tool calls denied at runtime

## Concepts
- skill curation
- class-level skills
- protected skills
- skill library maintenance

## Files
- `skill-library-maintenance`

_Importance: 5 · Confidence: 1_

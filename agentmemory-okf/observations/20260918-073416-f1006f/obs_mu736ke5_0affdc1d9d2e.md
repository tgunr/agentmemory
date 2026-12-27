---
type: FileRead
title: Read skill-library-maintenance SKILL.md
description: /Users/davec/.hermes/skills/rare/skill-library-maintenance/SKILL.md
resource: agentmemory://observation/obs_mu736ke5_0affdc1d9d2e
tags: ["skill library maintenance", "class-level vs session-level skills", "protected skills", "META task", "user-preference embedding", "fileread"]
timestamp: 2026-09-18T15:01:28.633340+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

Read the SKILL.md for the rare skill-library-maintenance skill, which governs how the agent curates its own skill library. The document establishes that skill maintenance is a META task producing only skill/memory changes, defines a four-step preference-ordered decision procedure for incorporating new learning, lists protected skill categories that cannot be edited, and specifies that user preferences belong in SKILL.md bodies. Content was truncated at line 70.

## Facts
- Skill name: skill-library-maintenance, category: rare, description: "Curate class-level skills; never edit protected ones."
- Triggered by requests to review/update skill library, self-improvement directives, end-of-session curation, or proactively after corrections/new techniques/workflow fixes.
- It is a META task: deliverable is skill/memory changes, not user-facing work; only memory and skill-management tools available.
- Decision procedure preference order: (1) update currently-loaded curator-managed skill, (2) update existing umbrella skill, (3) add support file under existing umbrella (references/templates/scripts), (4) create new class-level umbrella skill only if no existing skill covers the class.
- Protected skills (DO NOT edit): bundled skills, hub-installed skills (metadata.source.repository points to 3rd-party repo), skills in skills.external_dirs, PINNED skills (blocks even content updates).
- Signals warranting action: user style/tone/format/verbosity corrections, user workflow/approach corrections, non-trivial techniques or fixes, outdated or wrong loaded skills.
- User preferences go in SKILL.md body, not just memory: skills capture "how to do this class of task for this user".
- File content was truncated after line 70 (~100 lines offset from line 1).

## Concepts
- skill library maintenance
- class-level vs session-level skills
- protected skills
- META task
- user-preference embedding

## Files
- `/Users/davec/.hermes/skills/rare/skill-library-maintenance/SKILL.md`

_Importance: 6 · Confidence: 1_

---
type: Observation
title: Loaded skill-library-maintenance meta-skill
description: Skill library curation rules for class-level skills and protected edits
resource: agentmemory://observation/obs_murajl0l_f384059a29d0
tags: ["skill library maintenance", "class-level skills", "skill curation", "protected skills", "meta task", "memory vs skill embedding", "SKILL.md", "references templates scripts", "observation"]
timestamp: 2026-10-02T18:22:56.801541+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

The agent loaded the skill-library-maintenance skill to guide curating the skill library as a meta task. The skill defines class-level skill design rules, a preference-ordered update procedure, support-file conventions, and a list of protected skills that cannot be edited. This matters because future curation decisions must respect these boundaries and avoid session-specific or protected-skill modifications.

## Facts
- The loaded skill is named skill-library-maintenance, described as "Curate class-level skills; never edit protected ones", and is categorized as rare.
- It is a META task: the deliverable is skill/memory changes, and only memory and skill-management tools are available; other tool calls are denied at runtime.
- The core principle is class-level, not session-level: skills must have stable names that make sense next month, avoiding one-session-one-skill entries like fix-x-today or debug-y-2026-08-12.
- The decision procedure order is: update a currently loaded curator-managed skill, update an existing umbrella via skills_list plus skill_view, add a support file under an existing umbrella (references/ for session detail or knowledge banks, templates/ for starters, scripts/ for re-runnable actions), and only create a new class-level umbrella when nothing existing covers the class.
- Protected skills that must not be edited include bundled skills, hub-installed skills identified by metadata.source.repository pointing to a third-party repo, skills in skills.external_dirs, pinned skills via hermes curator pin, and user-owned skills.
- User corrections to style, tone, format, verbosity, or workflow are first-class skill signals, and such preferences belong in the SKILL.md body rather than only in memory.
- Signals warranting action include user corrections, workflow/approach/sequence corrections, non-trivial techniques or debugging paths, and skills that were consulted and turned out wrong, incomplete, or outdated.

## Concepts
- skill library maintenance
- class-level skills
- skill curation
- protected skills
- meta task
- memory vs skill embedding
- SKILL.md
- references templates scripts

_Importance: 3 · Confidence: 1_

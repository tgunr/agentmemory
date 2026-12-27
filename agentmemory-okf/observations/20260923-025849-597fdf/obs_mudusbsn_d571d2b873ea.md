---
type: Observation
title: Loaded skill-library-maintenance curation rules
description: Read skill content for a meta task about curating class-level skills and memories
resource: agentmemory://observation/obs_mudusbsn_d571d2b873ea
tags: ["skill library maintenance", "class-level skills", "SKILL.md", "references directory", "protected skills", "memory curation", "Hermes skill management", "observation"]
timestamp: 2026-09-23T08:40:50.614488+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 6
confidence: 1
---
# Summary

The agent loaded the skill-library-maintenance skill to guide a meta curation review. The skill defines class-level skill structure, update/create priorities, support-file conventions, and strict protection rules. These rules matter because future maintenance must avoid editing protected skills and must encode durable lessons at the appropriate class level.

## Facts
- The loaded skill is skill-library-maintenance, described as curating class-level skills and never editing protected ones; category rare.
- The task is meta: the deliverable is skill/memory changes, and only memory/skill-management tools are available; other tool calls are denied at runtime.
- Skills should be class-level with rich SKILL.md files and a references/ directory for session-specific detail, not narrow one-session-one-skill entries like fix-x-today or debug-y-date.
- Decision order: update a currently loaded skill only if curator-managed; update an existing umbrella via skills_list and skill_view when no loaded skill fits; add a support file under an umbrella; create a new class-level umbrella only if no existing skill covers the class.
- Support files include references/<topic>.md for session-specific detail such as error transcripts, repro recipes, provider quirks, and condensed knowledge banks such as quoted research, API docs, and domain notes; templates/<name>.<ext> for starter files; scripts/<name>.<ext> for re-runnable actions; add a one-line pointer in SKILL.md for each new file.
- Warranted actions include user corrections to style, tone, format, verbosity, workflow, approach, or sequence; new techniques, fixes, workarounds, debugging paths, or tool-usage patterns; or a consulted skill proving wrong, incomplete, or outdated.
- User style/format/workflow preferences belong in the governing SKILL.md body, not only memory; memory captures user and operational state, while skills capture how to do that class of task for this user.
- Protected skills must not be edited: bundled skills shipped with Hermes such as hermes-agent, hub-installed skills via hermes skills install with metadata.source.repository pointing to a third-party GitHub/remote repo, skills in skills.external_dirs, pinned skills via hermes curator pin, and user-owned skills; writes are refused.

## Concepts
- skill library maintenance
- class-level skills
- SKILL.md
- references directory
- protected skills
- memory curation
- Hermes skill management

_Importance: 6 · Confidence: 1_

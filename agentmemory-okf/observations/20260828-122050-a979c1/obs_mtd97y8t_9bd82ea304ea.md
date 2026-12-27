---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create action for projects-use-workflow
resource: agentmemory://observation/obs_mtd97y8t_9bd82ea304ea
tags: ["skill management", "YAML frontmatter", "system-prompt budget", "CD marker", "session-history linkage", "multi-profile propagation", "projects.py", "error"]
timestamp: 2026-08-28T17:57:25.658839+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the projects-use-workflow skill because its YAML description field was 149 characters, exceeding the 60-character system-prompt budget. Descriptions must be a single sentence beginning with the trigger and ending with a period; excess text is truncated to 57 chars plus ellipsis, which destroys the routing signal. All detailed documentation about the `use` command, CD marker, and multi-profile propagation must live in the skill body instead.

## Facts
- Skill name: projects-use-workflow, category: productivity, action: create
- Error: description is 149 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Longer descriptions are truncated to 57 chars + "...", destroying routing signal; detail must move into the skill body
- Skill documents the `use` command in projects.py registry manager at ~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py
- projects.py is duplicated across ~10 profiles; edits do not propagate automatically
- Design includes CD: marker output, session-history linkage, and state.db cwd update

## Concepts
- skill management
- YAML frontmatter
- system-prompt budget
- CD marker
- session-history linkage
- multi-profile propagation
- projects.py

## Files
- `~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_

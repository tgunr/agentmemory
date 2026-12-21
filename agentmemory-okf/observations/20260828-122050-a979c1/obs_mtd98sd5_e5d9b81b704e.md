---
type: Error
title: Skill create rejected: description exceeds 60-char budget
description: skill_manage create action for projects-use-workflow
resource: agentmemory://observation/obs_mtd98sd5_e5d9b81b704e
tags: ["skill creation validation", "description length limit", "projects registry session propagation", "CD marker subprocess pattern", "error"]
timestamp: 2026-08-28T17:58:04.694963+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

The skill_manage create action for projects-use-workflow failed because the YAML description was 75 characters, exceeding the 60-character system-prompt budget. Long descriptions are truncated to 57 chars + "...", which destroys routing signal, so all detail must live in the skill body. The skill documents the `use` command that links sessions to projects, updates state.db cwd, and emits a `CD:` marker since the projects.py subprocess cannot change the agent's persistent working directory.

## Facts
- Skill name: projects-use-workflow, category: productivity, action: create
- Error: Description is 75 chars — new skills must fit the 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates longer descriptions to 57 chars + "...", destroying the routing signal
- Detail must be moved into the skill body instead of the description field
- Skill documents the `use` command in projects.py registry manager at ~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py
- projects.py is duplicated across 10 profile copies (9 per-profile + 1 global fallback)
- `use` command: registry link, state.db cwd update, and parseable `CD: <path>` marker for agent to cd
- Session id resolution: --session arg > $HERMES_SESSION_ID > $HERMES_SESSION_KEY; errors if none available

## Concepts
- skill creation validation
- description length limit
- projects registry session propagation
- CD marker subprocess pattern

## Files
- `~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_

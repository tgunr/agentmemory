---
type: file_edit
title: Patched projects-use-workflow skill with 'When to Use' section
description: skill_manage patch action added usage guidance to SKILL.md
resource: agentmemory://observation/obs_mtd99dy3_4095ff6c3e3f
tags: ["skill documentation patch", "multi-profile propagation", "projects registry manager", "file_edit"]
timestamp: 2026-08-28T17:58:32.664378+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the projects-use-workflow skill's SKILL.md, inserting a "When to Use" section that documents scenarios for loading the skill (adding subcommands, debugging sidebar session issues, re-propagating features, diagnosing quick command shell behavior). This preserves design context for the `use` command in projects.py across duplicated profile copies.

## Facts
- Tool: skill_manage with action "patch" on skill "projects-use-workflow"
- Inserted a "## When to Use" section between the intro and "## What `use` does"
- File edited: SKILL.md in the projects-use-workflow skill
- References projects.py at ~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py
- Patch succeeded with 1 replacement

## Concepts
- skill documentation patch
- multi-profile propagation
- projects registry manager

## Files
- `~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py`
- `SKILL.md in skill projects-use-workflow`

_Importance: 5 · Confidence: 1_

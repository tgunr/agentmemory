---
type: file_edit
title: Added head -n1 to project switch command in SKILL.md
description: projects-use-workflow skill documentation
resource: agentmemory://observation/obs_mtdabrwz_0b0507accdb4
tags: ["shell command piping", "head -n1", "documentation edit", "file_edit"]
timestamp: 2026-08-28T18:28:23.697008+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 4
confidence: 1
---
# Summary

A patch edit updated the one-liner shell command in the projects-use-workflow SKILL.md documentation. The change adds "| head -n1" to the python3 projects.py switch invocation so that only the first line of output is captured when changing into a project directory. This prevents issues if the switch command outputs multiple lines.

## Facts
- Modified /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
- Changed cd command to pipe projects.py switch output through head -n1
- Ensures only the first line of the resolved project path is used
- switch prints resolved path with no state.db write or marker, making it safe
- Lint was skipped because .md files have no linter

## Concepts
- shell command piping
- head -n1
- documentation edit

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md`

_Importance: 4 · Confidence: 1_

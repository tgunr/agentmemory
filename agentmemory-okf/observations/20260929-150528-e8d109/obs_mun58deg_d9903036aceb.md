---
type: CommandRun
title: Verify i18n keys in en.ts
description: Checked for project switcher and status translation entries
resource: agentmemory://observation/obs_mun58deg_d9903036aceb
tags: ["i18n", "project switcher", "commandrun"]
timestamp: 2026-09-29T20:43:10.931825+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

Ran a Python substring check against en.ts to confirm i18n entries exist. The project switcher object, its section header, and toggleLabel binding are absent, while toggleProject and status.unread are present.

## Facts
- File inspected: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Found: toggleProject: 'Project'
- Found: status.unread pluralization function
- Missing: projectSwitcher object (title/allProjects/newProject)
- Missing: 'project-switcher' section header
- Missing: toggleLabel: copy.toggleProject binding

## Concepts
- i18n
- project switcher

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_

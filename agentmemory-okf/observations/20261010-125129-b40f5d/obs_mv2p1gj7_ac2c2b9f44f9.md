---
type: CommandRun
title: i18n projects keys found in en.ts
description: grep for toggleWorkspace, toggleProject, projects in i18n/en.ts
resource: agentmemory://observation/obs_mv2p1gj7_ac2c2b9f44f9
tags: ["i18n", "localization", "translation keys", "grep search", "commandrun"]
timestamp: 2026-10-10T17:54:13.360724+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

A terminal grep searched i18n/en.ts for project/workspace toggle keys and found five matches across the file, including an import from en_projects.ts and usages of projects and showProjects keys. This helps locate where workspace/project-related English translations are defined for potential refactoring or key auditing.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/src
- Match at line 12: import { enProjects } from './en_projects'
- Match at line 2437: projects: 'Projects'
- Match at line 3312: showProjects: 'Show projects'
- Match at line 3330: projects: enProjects
- Match at line 4267: toggleWorkspace: 'Workspace'
- Exit code 0, no error

## Concepts
- i18n
- localization
- translation keys
- grep search

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en_projects.ts`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Search for project settings and folder i18n labels
description: Terminal grep search in desktop app source returned no project settings matches but revealed English i18n folder labels
resource: agentmemory://observation/obs_mxyhjd53_f11cb80567c5
tags: ["grep search", "i18n localization", "TypeScript/React desktop app", "project folders", "commandrun"]
timestamp: 2026-12-22T09:12:14.151529+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A terminal search looked for project-settings and project-management identifiers in the desktop app source and found no matches, while revealing project folder localization strings in the English project i18n file. This suggests the actual settings identifiers may be named differently or absent from those search patterns.

## Facts
- Terminal command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/src and completed with exit code 0 and no error.
- First grep for Project settings, projectSettings, Edit project, and manageProject across *.ts and *.tsx excluding test files produced no output.
- Grep in i18n/en_projects.ts returned createDesc: 'Name a workspace and add one or more folders.', foldersLabel: 'Folders', and noFolders: 'No folders added yet.'

## Concepts
- grep search
- i18n localization
- TypeScript/React desktop app
- project folders

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en_projects.ts`

_Importance: 2 · Confidence: 1_

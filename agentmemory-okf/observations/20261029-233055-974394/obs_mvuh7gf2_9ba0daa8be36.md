---
type: FileRead
title: Read sidebar projects i18n English and type definitions
description: Checked en_projects.ts, types_projects.ts, and index.ts project references
resource: agentmemory://observation/obs_mvuh7gf2_9ba0daa8be36
tags: ["i18n", "TypeScript", "sidebar projects", "fileread"]
timestamp: 2026-10-30T04:32:29.145856+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

Inspected the English project sidebar translations and their TypeScript interface to understand the available keys and structure. The grep against index.ts did not show project references in the captured output.

## Facts
- en_projects.ts exports enProjects typed as Translations['sidebar']['projects'] with project sidebar copy keys.
- types_projects.ts defines the SidebarProjectsTranslations interface matching that copy shape.
- The captured grep for "projects" in index.ts showed no visible matches.

## Concepts
- i18n
- TypeScript
- sidebar projects

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en_projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types_projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/index.ts`

_Importance: 2 · Confidence: 1_

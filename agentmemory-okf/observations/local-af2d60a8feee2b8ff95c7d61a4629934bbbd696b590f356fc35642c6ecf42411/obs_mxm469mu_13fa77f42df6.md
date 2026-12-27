---
type: CommandRun
title: Recursive grep found conflict markers in 11 files
description: Repository scan for unresolved Git-style merge markers
resource: agentmemory://observation/obs_mxm469mu_13fa77f42df6
tags: ["Git conflict markers", "recursive file search", "TypeScript test files", "i18n resource review", "merge conflict resolution", "commandrun"]
timestamp: 2026-12-13T17:24:53.958606+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 6
confidence: 1
---
# Summary

A repository-wide search found files containing unresolved Git-style conflict markers. This likely indicates leftover merge conflict text in desktop UI code, tests, and translation resources that may need review or resolution.

## Facts
- Ran a recursive grep from /Users/davec/.hermes/hermes-agent, excluding .git and node_modules.
- Search pattern targeted lines beginning with seven less-than characters followed by a space, a common Git conflict-marker prefix.
- Command completed with exit code 0 after 33848 ms and no error message.
- The grep returned 11 matching files across desktop app source, tests, i18n locale files, and an i18n JSON resource.

## Concepts
- Git conflict markers
- recursive file search
- TypeScript test files
- i18n resource review
- merge conflict resolution

## Files
- `./apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`
- `./apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`
- `./apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx`
- `./apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `./apps/desktop/src/i18n/de.ts`
- `./apps/desktop/src/i18n/es.ts`
- `./apps/desktop/src/i18n/en.ts`
- `./apps/desktop/src/i18n/fr.ts`
- `./apps/desktop/src/i18n/overlay-gaps.json`
- `./apps/desktop/src/i18n/types.ts`
- `./apps/desktop/src/i18n/ru.ts`

_Importance: 6 · Confidence: 1_

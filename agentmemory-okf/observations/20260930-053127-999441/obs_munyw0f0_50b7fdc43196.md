---
type: CommandRun
title: projectSwitcher i18n key missing from HEAD translations
description: Searched hermes-agent repo for projectSwitcher in git HEAD i18n files vs working-tree component
resource: agentmemory://observation/obs_munyw0f0_50b7fdc43196
tags: ["i18n translation keys", "React t() translation usage", "missing translation key", "commandrun"]
timestamp: 2026-09-30T10:33:22.713726+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 4
confidence: 1
---
# Summary

The command searched git HEAD translation files and the working-tree sidebar component for the projectSwitcher i18n key. It found that projectSwitcher is absent from both types.ts and en.ts at HEAD, yet the component project-dropdown-switcher.tsx uses t.projectSwitcher at line 44 and invokes goToProject with newSession: true at line 77. This indicates a missing or incomplete translation key for the project switcher feature.

## Facts
- Command ran in ~/.hermes/hermes-agent with exit code 0
- projectSwitcher not found in HEAD:apps/desktop/src/i18n/types.ts
- projectSwitcher not found in HEAD:apps/desktop/src/i18n/en.ts
- Working-tree apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx references t.projectSwitcher at line 44
- Same component calls goToProject(id, { newSession: true }) at line 77

## Concepts
- i18n translation keys
- React t() translation usage
- missing translation key

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 4 · Confidence: 1_

---
type: FileRead
title: Inspected i18n strings and type definitions for projectSwitcher insertion
description: Hermes agent desktop app localization files
resource: agentmemory://observation/obs_munyztt2_9ba07ae0258e
tags: ["i18n localization", "TypeScript type definitions", "projectSwitcher feature", "internacionalización", "fileread"]
timestamp: 2026-09-30T10:36:20.770621+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 3
confidence: 1
---
# Summary

Inspected English i18n strings and corresponding TypeScript type definitions in the Hermes desktop app to locate where projectSwitcher fields should be added before the modelAssignment section. This is preparatory work for extending localization support with a project switcher feature.

## Facts
- Read apps/desktop/src/i18n/en.ts lines 4740-4746 showing English strings: toggleVersion, toggleFreeTier, toggleWorkspace, cacheHitRateTitle, tokensPerSecondTitle, agents, closeAgents
- Read apps/desktop/src/i18n/types.ts lines 2818-2824 showing TypeScript types: failedRename and modelAssignment block with saveFailed, confirmTitle, confirmDetail
- Command identified insert point for projectSwitcher before modelAssignment at line 2821
- Terminal exit code 0, command completed successfully

## Concepts
- i18n localization
- TypeScript type definitions
- projectSwitcher feature
- internacionalización

## Files
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_

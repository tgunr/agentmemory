---
type: FileRead
title: Deep link route handling in use-desktop-integrations.ts
description: Inspected deeplink-routes.ts and composer-blueprint handling around lines 470-560
resource: agentmemory://observation/obs_mxuao876_43a2b2d1cbdd
tags: ["deep link routing", "composer integration", "blueprint command", "fileread"]
timestamp: 2026-12-19T10:48:59.010096+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

A grep and sed inspection of the desktop deep-link integration code revealed how composer-blueprint deep links are resolved into composer commands, alongside plugin and skill install actions and open/ navigation fallbacks.

## Facts
- deeplink-routes.ts defines a 'composer-blueprint' action type with name and params fields
- use-desktop-integrations.ts imports requestComposerFocus and requestComposerInsert from composer/focus
- composer-blueprint action builds a `/blueprint <name> [slots]` command and inserts it into the main composer in block mode, then focuses it
- Also handled action types: plugin-catalog-install, plugin-install, skill-install
- Non-core actions fall through to pathFromHermesDeepLink for open/ navigation deep links, then navigate(path)
- Reserved kinds and unsafe paths are rejected by the resolver

## Concepts
- deep link routing
- composer integration
- blueprint command

## Files
- `apps/desktop/src/lib/deeplink-routes.ts`
- `apps/desktop/src/app/contrib/hooks/use-desktop-integrations.ts`

_Importance: 5 · Confidence: 1_

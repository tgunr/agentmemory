---
type: CommandRun
title: Grep search for chat deep link target in desktop app
description: Terminal command searched TypeScript files and markdown docs for chat/deep-link references
resource: agentmemory://observation/obs_mxuapg8i_c07be816eefc
tags: ["deep linking", "desktop app routing", "grep search", "commandrun"]
timestamp: 2026-12-19T10:49:56.082068+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched for 'chat' string references in desktop app TypeScript files and deep-link documentation. It found 'chat' defined as a deep link target at line 22 of hermes-open-target.ts, while the deep-link documentation search in the user guide markdown returned no results.

## Facts
- Command searched for 'chat' in apps/desktop/src/lib/hermes-open-target.ts and apps/desktop/src/lib/deeplink-routes.ts
- Found 'chat' at line 22 of apps/desktop/src/lib/hermes-open-target.ts
- Search for deep-link/deepLink/deeplink in apps/docs/content/en/user-guide/desktop.md returned no matches
- Command exit code was 0, duration 129ms
- Task ID: 6e4e76fb-812b-40d9-81bf-159287c396ea

## Concepts
- deep linking
- desktop app routing
- grep search

## Files
- `apps/desktop/src/lib/hermes-open-target.ts`
- `apps/desktop/src/lib/deeplink-routes.ts`
- `apps/docs/content/en/user-guide/desktop.md`

_Importance: 3 · Confidence: 1_

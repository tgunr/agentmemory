---
type: CommandRun
title: Merge conflict marker found in zh.ts
description: One unresolved conflict in desktop Chinese i18n translations
resource: agentmemory://observation/obs_mxm3ytfh_f2a822323c50
tags: ["merge conflict", "i18n", "zh.ts", "commandrun"]
timestamp: 2026-12-13T17:19:06.365523+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 4
confidence: 1
---
# Summary

A terminal check found one unresolved Git merge conflict in the Chinese translation file. The conflict is between the existing moreProjects key and new keys for archived/sidebar projects, so it must be resolved before the desktop i18n file can be used.

## Facts
- Command found 1 conflict marker in apps/desktop/src/i18n/zh.ts
- HEAD side contains moreProjects: '更多项目'
- Incoming side contains projects: '项目', toggleProjects: '项目', and allProjects: '所有项目'
- Conflict originates from feat(desktop): archive Projects from sidebar and switch them from statusbar

## Concepts
- merge conflict
- i18n
- zh.ts

## Files
- `apps/desktop/src/i18n/zh.ts`

_Importance: 4 · Confidence: 1_

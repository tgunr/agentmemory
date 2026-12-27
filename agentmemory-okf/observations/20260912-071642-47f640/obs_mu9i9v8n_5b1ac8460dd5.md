---
type: Search
title: Statusbar contribution usage found in surfaces and shell
description: Searched useStatusbarContributions and ContribRender references in desktop app
resource: agentmemory://observation/obs_mu9i9v8n_5b1ac8460dd5
tags: ["statusbar contributions", "useStatusbarContributions hook", "ContribRender component", "search"]
timestamp: 2026-09-20T07:39:29.252239+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Searched the desktop app codebase for statusbar contribution patterns. Found that surfaces.tsx uses useStatusbarContributions hook to retrieve left/right statusbar items, and statusbar-controls.tsx uses ContribRender component to render contribution items. This reveals how statusbar contributions are wired between the contrib system and the shell UI.

## Facts
- useStatusbarContributions imported from './panes' in src/app/contrib/surfaces.tsx line 32
- useStatusbarContributions('left') and ('right') called at lines 88-89 in surfaces.tsx to get extra statusbar items
- ContribRender imported from '@/contrib/react/boundary' in src/app/shell/statusbar-controls.tsx line 16
- ContribRender renders item.render at line 231 in statusbar-controls.tsx

## Concepts
- statusbar contributions
- useStatusbarContributions hook
- ContribRender component

## Files
- `src/app/contrib/surfaces.tsx`
- `src/app/shell/statusbar-controls.tsx`

_Importance: 5 · Confidence: 1_

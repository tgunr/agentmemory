---
type: Search
title: Located useWorkspaceStatusbarItem usage in statusbar hook
description: Grep across shell hooks found import and call site, but no local export definition
resource: agentmemory://observation/obs_mxixdjcb_0e11305ce76c
tags: ["React hooks", "workspace statusbar item", "search"]
timestamp: 2026-12-11T11:51:17.291199+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 2
confidence: 1
---
# Summary

A search of the desktop shell hooks found the hook is consumed in use-statusbar-items.tsx but not defined there; its implementation likely lives in the referenced workspace-statusbar-item module. This narrows the next inspection target for understanding statusbar workspace item behavior.

## Facts
- apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx imports useWorkspaceStatusbarItem from '@/app/shell/workspace-statusbar-item'.
- apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx calls useWorkspaceStatusbarItem around line 396.
- The attempted grep for an exported definition in apps/desktop/src/app/shell/hooks/ returned no matching lines.

## Concepts
- React hooks
- workspace statusbar item

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/app/shell/workspace-statusbar-item`

_Importance: 2 · Confidence: 1_

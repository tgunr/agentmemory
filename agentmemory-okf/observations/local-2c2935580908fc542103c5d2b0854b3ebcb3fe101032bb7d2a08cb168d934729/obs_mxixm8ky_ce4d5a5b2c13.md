---
type: CommandRun
title: grep found statusbar menu function definitions and usages
description: Searched ~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
resource: agentmemory://observation/obs_mxixm8ky_ce4d5a5b2c13
tags: ["statusbar items", "project hierarchy menu", "TypeScript function definitions", "commandrun"]
timestamp: 2026-12-11T11:58:03.250771+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A terminal grep searched the statusbar items hook for two related functions. It located withoutRetiredItems at line 222 and buildProjectHierarchyMenuItems at line 225, plus their call sites at lines 793 and 1000. This establishes where project hierarchy menu construction and retired-item filtering are defined and used in the desktop shell.

## Facts
- Command: grep -n "buildProjectHierarchyMenuItems\|withoutRetiredItems" on use-statusbar-items.tsx
- Line 222: function withoutRetiredItems(items: readonly StatusbarItem[], redesign: boolean): readonly StatusbarItem[] definition
- Line 225: function buildProjectHierarchyMenuItems definition
- Line 793: usage ...buildProjectHierarchyMenuItems(projectTree, currentProjectId, enterProject)
- Line 1000: usage ...withoutRetiredItems(coreLeftStatusbarItems, simplifiedAgents)...
- Command exit code 0, status ok, duration 95ms

## Concepts
- statusbar items
- project hierarchy menu
- TypeScript function definitions

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_

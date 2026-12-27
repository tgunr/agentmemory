---
type: CommandRun
title: Found statusbar contribution functions in panes.tsx
description: grep search for statusbar-related exports in Hermes desktop app
resource: agentmemory://observation/obs_mu9ia18k_b941c65bfb5a
tags: ["statusbar contributions", "registry group setter", "Hermes desktop app", "commandrun"]
timestamp: 2026-09-20T07:39:37.025309+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched for statusbar-related symbols in the Hermes desktop application's panes.tsx file. Two key exports were found: useStatusbarContributions hook at line 122 and setStatusbarItemGroup registry setter at line 178, both related to managing status bar item contributions.

## Facts
- useStatusbarContributions is exported at line 122 of src/app/contrib/panes.tsx
- setStatusbarItemGroup is exported at line 178 of src/app/contrib/panes.tsx
- File path searched: ~/.hermes/hermes-agent/apps/desktop/src/app/contrib/panes.tsx
- setStatusbarItemGroup is defined as registryGroupSetter<StatusbarItem>('statusBar')
- useStatusbarContributions takes a side parameter of type 'left' | 'right' and returns StatusbarItem[]

## Concepts
- statusbar contributions
- registry group setter
- Hermes desktop app

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/contrib/panes.tsx`

_Importance: 4 · Confidence: 1_

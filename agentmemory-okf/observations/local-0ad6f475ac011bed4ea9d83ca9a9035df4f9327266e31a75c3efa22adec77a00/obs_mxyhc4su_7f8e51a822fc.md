---
type: CommandRun
title: Inspected use-background-sync hook for workspace settings references
description: Terminal command read lines 1570-1610 and grepped workspace settings in desktop src
resource: agentmemory://observation/obs_mxyhc4su_7f8e51a822fc
tags: ["background sync", "useEffect", "cross-process synchronization", "workspace settings", "cron jobs", "commandrun"]
timestamp: 2026-12-22T09:06:36.750318+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the use-background-sync hook to understand how workspace settings changes trigger refreshes. The output revealed cross-process synchronization patterns where projects.changed ticks from external writers (including `set_primary` from workspace settings) refresh the projects list and sidebar tree, while cron jobs refresh via scheduler ticks with a poll backstop. No other workspace settings references exist in the source tree.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop/src, duration 1185ms, exit code 0
- Read app/contrib/hooks/use-background-sync.ts lines 1570-1610 showing two useEffect blocks for cron jobs and projects changes
- Projects change useEffect handles writers in OTHER processes including `set_primary` from workspace settings (comments reference #53046, #56757)
- Cron jobs useEffect refreshes on cron.change tick and falls back to visible poll backstop
- Grep for "workspace settings"/"workspaceSettings" found only the comment in use-background-sync.ts:1590, no other source matches

## Concepts
- background sync
- useEffect
- cross-process synchronization
- workspace settings
- cron jobs

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/contrib/hooks/use-background-sync.ts`

_Importance: 4 · Confidence: 1_

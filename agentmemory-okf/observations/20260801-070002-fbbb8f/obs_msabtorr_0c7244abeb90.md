---
type: Search
title: Located projectNameForCwd function and usages
description: grep search across desktop app source for projectNameForCwd
resource: agentmemory://observation/obs_msabtorr_0c7244abeb90
tags: ["projectNameForCwd", "project store", "status bar hook", "search"]
timestamp: 2026-08-01T12:07:18.180068+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

A grep search found the projectNameForCwd function definition in the projects store, its usage in the status bar items hook to derive project names from current working directory, and corresponding unit tests validating path-to-name mapping behavior.

## Facts
- projectNameForCwd is defined in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts at line 321 with signature (cwd: string): null | string
- It is imported and used in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx at lines 22 and 216
- Tests exist in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.test.ts covering paths returning 'Website', 'Monorepo', and null for unmatched/empty paths

## Concepts
- projectNameForCwd
- project store
- status bar hook

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.test.ts`

_Importance: 4 · Confidence: 1_

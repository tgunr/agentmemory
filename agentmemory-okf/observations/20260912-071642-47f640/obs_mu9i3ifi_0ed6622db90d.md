---
type: CommandRun
title: Explored plugin contrib areas for statusBar usage
description: Searched bundled plugins for statusbar references and registered contrib areas
resource: agentmemory://observation/obs_mu9i3ifi_0ed6622db90d
tags: ["plugin contrib areas", "statusBar registration", "バンドルプラグイン", "commandrun"]
timestamp: 2026-09-20T07:34:32.716493+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Ran a grep to find statusbar/statusBar usage and contrib area registrations across bundled plugins. Discovered that hello-runtime contributes to statusBar.right, kanban references a statusbar count, and hermes-bots contributes to the panes area. This maps which UI regions plugins occupy.

## Facts
- src/plugins/hello-runtime/plugin.runtime.js line 33 registers area: 'statusBar.right'
- src/plugins/kanban/plugin.tsx line 3 mentions a live statusbar count in a comment
- src/plugins/hermes-bots/plugin.tsx lines 369 and 422 register area: 'panes'
- Command searched plugin.runtime.js, .tsx, and .ts files under src/plugins

## Concepts
- plugin contrib areas
- statusBar registration
- バンドルプラグイン

## Files
- `src/plugins/hello-runtime/plugin.runtime.js`
- `src/plugins/kanban/plugin.tsx`
- `src/plugins/hermes-bots/plugin.tsx`

_Importance: 4 · Confidence: 1_

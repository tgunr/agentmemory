---
type: CommandRun
title: Search for project switcher implementation
description: Exploring desktop source code for project switching logic
resource: agentmemory://observation/obs_mwi1m4k3_aad2cacf0c67
tags: ["project switching", "statusbar hooks", "React hooks", "commandrun"]
timestamp: 2026-11-15T16:22:27.975725+00:00
source: agentmemory
session_id: local-e1e6499998c2ef29d74e9457a59fa7878a3c72c854a9497ca9e7d3769fa21a57
importance: 4
confidence: 1
---
# Summary

The user executed a series of grep and git commands to locate the implementation of the project switcher in the desktop application. The results point toward the statusbar hooks and recent commits related to project archiving/switching as key areas of interest.

## Facts
- Git log shows recent work on archiving projects from the sidebar and switching them from the statusbar (commit cc8ac42591).
- The hook `use-statusbar-items` is located in `apps/desktop/src/app/shell/hooks/`.
- Search for "project switcher" keywords returned no direct component matches in the initial head snippet, suggesting different naming conventions.

## Concepts
- project switching
- statusbar hooks
- React hooks

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx`

_Importance: 4 · Confidence: 1_

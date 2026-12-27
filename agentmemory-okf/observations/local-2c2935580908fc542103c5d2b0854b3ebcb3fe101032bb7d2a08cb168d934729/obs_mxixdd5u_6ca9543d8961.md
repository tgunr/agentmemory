---
type: FileRead
title: Read status bar hook section with unresolved merge conflict
description: Desktop status bar hook file, lines 388-447, one merge conflict
resource: agentmemory://observation/obs_mxixdd5u_6ca9543d8961
tags: ["React hooks", "Git merge conflict", "desktop status bar", "project tree", "workspace status item", "TypeScript", "fileread"]
timestamp: 2026-12-11T11:51:09.282327+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 2
confidence: 1
---
# Summary

A read of the desktop status bar hook returned only lines 388-447 of 990 and included one unresolved Git merge conflict. The conflict sits between the existing workspace status item logic and new project-tree/project-name derivation plus the change-workspace hook, so resolving it is needed before further edits. Session timing and context-usage breakdown code are also present in this range.

## Facts
- read_file read /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx with limit 60 and offset 388, returning lines 388-447 of 990 total; content was truncated and flagged one unresolved merge-conflict block.
- currentCwd is trimmed from liveCwdBelongsToFocus ? focusedStateCwd : '', focusedRowCwd, primaryCwd when primaryFocused, or empty string.
- The unresolved conflict spans lines 395-428: the HEAD side calls useWorkspaceStatusbarItem with busy, changeSessionCwd, and currentCwd; the incoming side adds projectTree via useStore($projectTree), projectName via useMemo(projectNameForCwd(currentCwd)), currentProjectId from projectScope === ALL_PROJECTS ? activeProjectId : projectScope, a currentProject lookup, and changeWorkspaceItem via useChangeWorkspaceItem.
- changeWorkspaceItem receives focusedRowConnectionId, focusedRuntimeId, focusedWorkspaceRemote, offerLocalReveal, and primaryFocused.
- sessionStartedAt is resolved by resolveSessionTimerSince using focusedStoredSessionId, primaryFocused, primarySessionStartedAt, tileFocus: tileSessionFocusStartedAt, and fallbackRuntimeStartedAt: focusedRuntimeStartedAt.
- contextUsage visibility checks useStore($statusbarHiddenIds).includes('context-usage'); useContextBreakdown exposes breakdown and loading.

## Concepts
- React hooks
- Git merge conflict
- desktop status bar
- project tree
- workspace status item
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 2 · Confidence: 1_

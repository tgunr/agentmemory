---
type: FileRead
title: WorktreeDialog component source
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/worktree-dialog.tsx
resource: agentmemory://observation/obs_msachukh_d59dfcd89f57
tags: ["React component", "Git worktree dialog", "Branch picker", "i18n", "fileread"]
timestamp: 2026-08-01T12:26:05.436524+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

Read worktree-dialog.tsx, which defines a shared React dialog for creating or converting git worktrees. It combines a sanitized branch-name input, a filterable BaseBranchPicker, and a convert-mode branch selector, gated by pending state and i18n labels. The component is reused by both the sidebar and a global keyboard shortcut, with the caller controlling open state.

## Facts
- Component: WorktreeDialog with WorktreeDialogProps interface (repoPath, onStarted, open, onOpenChange, initialBase)
- State fields: name, pending, convertMode, branches, branchesLoading, selectedBase
- Calls startWorkInRepo on submit and listRepoBranches to load branches from @/store/projects
- Uses SanitizedInput with gitRef sanitization for branch names
- Shared dialog triggered by sidebar StartWorkButton and composer ⌘⇧B hotkey; caller owns open state
- Uses useI18n() for translations under t.sidebar.projects

## Concepts
- React component
- Git worktree dialog
- Branch picker
- i18n

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/worktree-dialog.tsx`

_Importance: 5 · Confidence: 1_

---
type: FileRead
title: Read Hermes desktop English i18n projects section
description: Lines 3592-3646 of en.ts, showing project creation, folder management, session moves, and git worktree strings
resource: agentmemory://observation/obs_mun4cuju_3dc5ebbb34f7
tags: ["i18n localization", "TypeScript", "Hermes desktop app", "git worktree", "IDEA.md", "backend version compatibility", "fileread"]
timestamp: 2026-09-29T20:18:40.162291+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

The read exposed the English UI strings for the Hermes desktop app's project and worktree management feature. It covers creating projects and folders, generating ideas into IDEA.md, moving sessions between projects, and creating git worktrees, including stale-backend error messages. This is useful context for understanding localized project-management behavior and backend version constraints.

## Facts
- File is /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts with 5625 total lines and 267159 bytes; read returned lines 3592-3646 and was truncated.
- The projects i18n namespace includes keys for showAllSessions, sectionLabel, newButton, createTitle, createDesc, renameTitle, addFolderTitle, foldersLabel, ideaLabel, ideaGenerate, ideaShuffle, noFolders, create, and deleteConfirm.
- Idea placeholder states ideas are saved to IDEA.md; generate and shuffle-template actions exist for project ideas.
- Session project-move strings include movedTo, moveFailed, moveNoFolder, and moveNoProjects, plus reveal, copyPath, removeFromSidebar, and hide-from-sidebar behavior.
- Worktree strings include startWork, newWorktreeTitle, newWorktreeDesc, branchPlaceholder, baseBranchPlaceholder, worktreeStaleBackend, and convertBranch; stale-backend warnings note the backend must be updated for projects and git worktree APIs.
- Delete confirmation explicitly says files, git repos, and worktrees stay untouched when removing a saved project.

## Concepts
- i18n localization
- TypeScript
- Hermes desktop app
- git worktree
- IDEA.md
- backend version compatibility

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_

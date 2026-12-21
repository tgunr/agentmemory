---
type: CommandRun
title: Hermes update failed during desktop build
description: Update on main at /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_munyv9xi_80a5c99bd18c
tags: ["Hermes Agent update", "desktop packaged app build", "Vite build", "Rolldown transform", "i18n TypeScript syntax errors", "dirty working tree", "Node dependency preparation", "commandrun"]
timestamp: 2026-09-30T10:32:48.387363+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 6
confidence: 1
---
# Summary

A Hermes update ran on main and restored local changes after stashing them, but the desktop packaged app build failed during frontend bundling. The failure was caused by two syntax errors in src/i18n/en.ts around the modelAssignment and count mapping sections, after a dirty-tree build stamp warning. The desktop package therefore remains unbuilt, and fixing the i18n file or reviewing git diff/git status is needed before rerunning the update.

## Facts
- hermes update ran on the main channel with 1 running service across the default profile.
- Local changes were stashed as hermes-update-autostash-20260930-103216 and then restored on top of the updated codebase.
- The update cleared 101 stale __pycache__ directories, prepared Node dependencies, and built the TUI and web UI successfully.
- No Developer ID was configured, so the local desktop rebuild used ad-hoc signing with CSC_IDENTITY_AUTO_DISCOVERY disabled.
- The desktop packaged app build failed after writing build stamp f591ff4500c3 for main with a DIRTY working tree warning that packaged code may differ from that commit.
- Vite/Rolldown build failed in 13.36s with two errors in src/i18n/en.ts: line 3356 modelAssignment declaration missing an initializer and line 3367 count mapping had an unexpected token.
- The build stack used Node.js v26.7.0 and Vite v8.2.0.

## Concepts
- Hermes Agent update
- desktop packaged app build
- Vite build
- Rolldown transform
- i18n TypeScript syntax errors
- dirty working tree
- Node dependency preparation

## Files
- `src/i18n/en.ts`
- `apps/desktop/build/install-stamp.json`

_Importance: 6 · Confidence: 1_

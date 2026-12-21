---
type: file_edit
title: Exported refreshCrossProfilePulse from session list actions hook
description: Patch to use-session-list-actions.ts return object adding one function
resource: agentmemory://observation/obs_mrylfyil_68558b999185
tags: ["React hooks", "session list actions", "cross-profile pulse refresh", "hook return object export", "TypeScript desktop app", "file_edit"]
timestamp: 2026-07-24T07:03:19.666241+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 4
confidence: 1
---
# Summary

A patch edit added `refreshCrossProfilePulse` to the return object of a React hook that exposes session list action functions, making the function available to hook consumers. This is a small API surface change in a desktop app session module. The partial-read warning means the file should be re-read fully before further edits.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts
- Patch added `refreshCrossProfilePulse` to the object returned by the hook, placed between `refreshCronJobs` and `refreshMessagingSessions`
- Patch applied successfully (success: true); diff shows a single added line around line 317
- Linter was skipped because the LSP server handles .ts files
- Warning: file had only been partially read via offset/limit pagination; full re-read required before any overwrite

## Concepts
- React hooks
- session list actions
- cross-profile pulse refresh
- hook return object export
- TypeScript desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts`

_Importance: 4 · Confidence: 1_

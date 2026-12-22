---
type: file_edit
title: Removed unused imports from use-statusbar-items.tsx
description: Patch removed useNavigate and three switcher component imports
resource: agentmemory://observation/obs_muo7zgfy_42b0e8cab1f0
tags: ["unused imports removal", "TypeScript compilation errors", "React imports", "dead code elimination", "file_edit"]
timestamp: 2026-09-30T14:47:59.995411+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A patch edit cleaned up unused imports in use-statusbar-items.tsx, removing useNavigate and three sidebar switcher component imports. However, those symbols are still referenced later in the file body, so the edit introduced TypeScript compilation errors despite reporting success.

## Facts
- Removed import: useNavigate from 'react-router'
- Removed imports: ConnectionSwitcher, ProfileSwitcher, ProjectSwitcher from '@/app/chat/sidebar/*'
- Replaced removed import block with a single blank line
- LSP error: Cannot find name 'useNavigate' at line 773 (TS2552)
- LSP error: Cannot find name 'ConnectionSwitcher' at line 775 (TS2304)
- Edit reported success but introduced TypeScript errors due to dangling references

## Concepts
- unused imports removal
- TypeScript compilation errors
- React imports
- dead code elimination

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Search finds onNewSessionInWorkspace callback usage in sessions-section
description: grep of chat sidebar component reveals callback prop wired to child session creation
resource: agentmemory://observation/obs_msacpdy8_b072154bde5c
tags: ["React callback props", "TypeScript optional function type", "session creation wiring", "sidebar component", "commandrun"]
timestamp: 2026-08-01T12:31:57.149197+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 3
confidence: 1
---
# Summary

A terminal grep searched the chat app source for onNewSessionInWorkspace references, excluding sidebar/index.tsx. The callback prop is defined in sessions-section.tsx as an optional (path: null | string) => void and is passed down as onNewSession to three child component call sites, indicating how new session creation in a workspace is wired through the sidebar.

## Facts
- Prop defined at sessions-section.tsx:99: onNewSessionInWorkspace?: (path: null | string) => void
- Prop referenced at lines 166, 303, 331, and 362 in sessions-section.tsx
- Passed down to child components as onNewSession prop at three call sites
- sidebar/index.tsx was explicitly excluded from the grep results

## Concepts
- React callback props
- TypeScript optional function type
- session creation wiring
- sidebar component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/sessions-section.tsx`

_Importance: 3 · Confidence: 1_

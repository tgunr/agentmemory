---
type: Search
title: Search for statusbar and project related patterns
description: Searching within use-statusbar-items.tsx
resource: agentmemory://observation/obs_msaj1pb6_0a59db209aae
tags: ["React hooks", "Status bar management", "i18n", "State management", "search"]
timestamp: 2026-08-01T15:29:29.397831+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 4
confidence: 1
---
# Summary

The user searched for patterns related to the status bar and project status within the `use-statusbar-items.tsx` hook. This reveals the hook's dependencies, configuration options, and how it consumes session/gateway state to render status bar elements.

## Facts
- The file `use-statusbar-items.tsx` manages status bar items via the `useStatusbarItems` hook.
- Hook options include `agentsOpen`, `chatOpen`, `commandCenterOpen`, `requestGateway`, and `statusSnapshot`.
- The hook uses `useI18n` for translations with a `t.shell.statusbar` namespace.
- It interacts with session state via `useStoreSelector` and handles various UI components like `GlyphSpinner`.

## Concepts
- React hooks
- Status bar management
- i18n
- State management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_

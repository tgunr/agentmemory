---
type: FileRead
title: Read ConnectionGlyph component
description: /app/chat/sidebar/connection-glyph.tsx
resource: agentmemory://observation/obs_muo7tjko_5d84a1f50b76
tags: ["React component", "conditional rendering", "connection types", "UI iconography", "fileread"]
timestamp: 2026-09-30T14:43:24.116655+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

The file defines a lightweight React component used to display status icons for different connection types (local, cloud, ssh, network). This ensures visual consistency across the statusbar, fleet profile rail, and Bots rail.

## Facts
- ConnectionGlyph maps connection kinds to specific icons: 'local' -> Monitor, 'cloud' -> Cloud, 'ssh' -> Terminal, others -> Network.
- Component is designed to be dependency-free to avoid pulling in heavy stores.
- Uses SIDEBAR_ROW_LEAD for layout and text-(--ui-text-quaternary) for styling.
- Uses data attributes: data-connection-kind and data-slot="connection-glyph".

## Concepts
- React component
- conditional rendering
- connection types
- UI iconography

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-glyph.tsx`

_Importance: 3 · Confidence: 1_

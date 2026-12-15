---
type: FileRead
title: Read wiring.tsx imports and header
description: Examining the core layout tree wiring for Desktop app
resource: agentmemory://observation/obs_msacq1ms_8daba078a413
tags: ["React layout wiring", "nanostores", "tanstack react-query", "desktop controller hook chain", "layout tree", "fileread"]
timestamp: 2026-08-01T12:32:27.841118+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

The agent read the initial lines of the wiring configuration file to understand how core desktop features like sessions, terminal, and composer are wired together. This file serves as the integration point for the layout tree root.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/wiring.tsx
- Contains the minimal subset of DesktopController's hook chain for real features.
- Covers gateway boot, sessions list, click-to-resume, live transcript, composer send, and terminal.
- Uses @nanostores/react and @tanstack/react-query for state and data fetching.

## Concepts
- React layout wiring
- nanostores
- tanstack react-query
- desktop controller hook chain
- layout tree

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/wiring.tsx`

_Importance: 5 · Confidence: 1_

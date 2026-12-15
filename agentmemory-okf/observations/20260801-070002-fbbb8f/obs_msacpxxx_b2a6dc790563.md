---
type: FileRead
title: Read wiring.tsx imports and documentation
description: Exploring the core wiring logic for the Desktop application
resource: agentmemory://observation/obs_msacpxxx_b2a6dc790563
tags: ["feature wiring", "hook chain", "layout tree", "nanostores", "react-query", "fileread"]
timestamp: 2026-08-01T12:32:23.056999+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

The user is inspecting the core wiring logic that connects various desktop application features like gateway booting, session management, and the composer. This file serves as the central integration point for the desktop controller's hook chain.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/wiring.tsx
- The file manages the "real-featureset" wiring for the layout tree root.
- It implements a hook chain for gateway boot, sessions list, click-to-resume, live transcript, and composer send.
- Uses @nanostores/react, @tanstack/react-query, and react-router.

## Concepts
- feature wiring
- hook chain
- layout tree
- nanostores
- react-query

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/wiring.tsx`

_Importance: 5 · Confidence: 1_

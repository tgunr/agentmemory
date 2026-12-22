---
type: CommandRun
title: Inspected session context and status bar items in Hermes desktop app
description: Searched minified release JS and source hook for session context UI wiring
resource: agentmemory://observation/obs_mv2qezak_c2e9961651c3
tags: ["session context", "status bar items", "toggleSessionContext", "useStatusbarItems", "Hermes desktop app", "commandrun"]
timestamp: 2026-10-10T18:32:43.817069+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

Searched the Hermes desktop release bundle and source for session context UI integration. Found toggleSessionContext referenced in the minified app bundle connected to a status bar item with id `session-context`, and located the useStatusbarItems hook definition at line 96 in the source tree. session-context-rail and SessionContextRail were not present in the minified output.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop
- toggleSessionContext found at index 3016052 in release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/index-D8LKecIp.js
- session-context-rail and SessionContextRail not found in the minified JS (index -1)
- useStatusbarItems exported at line 96 of src/app/shell/hooks/use-statusbar-items.tsx
- Minified code shows toggleSessionContext wired to a status bar item with id `session-context`

## Concepts
- session context
- status bar items
- toggleSessionContext
- useStatusbarItems
- Hermes desktop app

## Files
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/index-D8LKecIp.js`
- `src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_

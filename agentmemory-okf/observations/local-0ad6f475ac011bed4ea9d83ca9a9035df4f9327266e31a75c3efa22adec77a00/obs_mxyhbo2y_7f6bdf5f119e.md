---
type: CommandRun
title: Searched portal-agent-projects.tsx for folder references
description: Grep in the chat sidebar portal component returned folder-related code comments and icons
resource: agentmemory://observation/obs_mxyhbo2y_7f6bdf5f119e
tags: ["React/TypeScript component inspection", "folder icon UI", "project sidebar", "commandrun"]
timestamp: 2026-12-22T09:06:15.082271+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A terminal grep searched the sidebar chat project portal component for "folder" and returned several relevant code comments and icon usages. This helps map where folder behavior appears in the file for later edits or debugging.

## Facts
- Line 90 defines DEFAULT_PROJECT_ICON = 'folder'.
- Lines 171-185 include a comment that a browser tab has no file manager and its folders are on the gateway serving it, plus Codicon usages for folder-opened and new-folder.
- Line 457 notes that an armed draft's own row renders here once its folder files it into the target.
- Line 639 notes Git-GUI parity with classic rows: copy needs a folder, and the toast repeats it.
- The command was run in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar and limited to the first 60 matches.

## Concepts
- React/TypeScript component inspection
- folder icon UI
- project sidebar

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/portal/portal-agent-projects.tsx`

_Importance: 2 · Confidence: 1_

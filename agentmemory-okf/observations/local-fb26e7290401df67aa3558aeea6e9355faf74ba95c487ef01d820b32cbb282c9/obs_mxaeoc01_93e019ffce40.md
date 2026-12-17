---
type: Search
title: Search for project and statusbar relationships
description: Searching for code patterns linking statusbar and project components
resource: agentmemory://observation/obs_mxaeoc01_93e019ffce40
tags: ["statusbar", "project management", "i18n", "React hooks", "search"]
timestamp: 2026-12-05T12:45:38.881354+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 4
confidence: 1
---
# Summary

The search was conducted to understand how the statusbar interacts with project selection and the sidebar. The results indicate a tight coupling between the statusbar, chat state, and the project tree.

## Facts
- Found 3 matches related to project and statusbar interaction
- session-focus.ts mentions statusbar following chat to avoid project jumping mid-click
- overlay-gaps.json contains localization keys for shell.statusbar.projects (ar, ja, zh-hant)
- use-statusbar-items.tsx contains logic regarding the statusbar's connection to the sidebar's project tree

## Concepts
- statusbar
- project management
- i18n
- React hooks

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-focus.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/overlay-gaps.json`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_

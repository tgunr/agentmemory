---
type: Search
title: Search for i18n section strings
description: Searching hermes-bots plugin for localization keys and usage
resource: agentmemory://observation/obs_mxmtd9hy_5afcfe4e00ec
tags: ["i18n", "localization", "TypeScript", "React UI", "search"]
timestamp: 2026-12-14T05:10:10.774373+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The search identified how roster section strings are defined in i18n-messages.ts, translated in i18n.ts, and consumed in the UI components. This provides a map for any upcoming localization or string-related changes in the hermes-bots plugin.

## Facts
- Found 154 matches related to roster section localization.
- i18n-messages.ts defines keys like newSection, newTitle, renameTitle, and namePlaceholder.
- i18n.ts contains English translations for these keys (e.g., 'New section', 'Rename section').
- user-sections-ui.tsx and roster-pane-toolbar.tsx use these localization keys via a 'b' object.

## Concepts
- i18n
- localization
- TypeScript
- React UI

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/user-sections-ui.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/roster-pane-toolbar.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/i18n-messages.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/i18n.ts`

_Importance: 3 · Confidence: 1_

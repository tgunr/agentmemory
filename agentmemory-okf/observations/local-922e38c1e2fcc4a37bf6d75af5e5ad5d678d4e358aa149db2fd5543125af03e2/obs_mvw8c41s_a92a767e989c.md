---
type: CommandRun
title: Explored UI-TUI components and status bar references
description: Listed src/components and grepped for statusBar/footer patterns in /Users/davec/.hermes/hermes-agent/ui-tui
resource: agentmemory://observation/obs_mvw8c41s_a92a767e989c
tags: ["React components", "TUI UI", "status bar", "footer", "file search", "commandrun"]
timestamp: 2026-10-31T09:59:42.205472+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to explore the UI-TUI component directory structure and identify which source files reference status bar or footer elements. The results show a React component-based TUI app with status bar logic spread across layout, chrome, overlay, and several overlay components, plus dedicated tests for app Chrome status rules.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/ui-tui
- src/components contains 43+ component files including appChrome, appLayout, agentsOverlay, billingOverlay, modelPicker, overlayPrimitives, subscriptionOverlay
- Files matching statusBar|StatusBar|footer: agentsOverlay.tsx, billingOverlay.tsx, modelPicker.tsx, appLayout.tsx, appChrome.tsx, overlayPrimitives.tsx, connectorsOverlay.tsx, subscriptionOverlay.tsx
- Test files referencing status rules: appChromeBlockedTimers.test.tsx, appChromeStatusRule.test.tsx
- Exit code 0, no errors

## Concepts
- React components
- TUI UI
- status bar
- footer
- file search

## Files
- `src/components/appChrome.tsx`
- `src/components/appLayout.tsx`
- `src/components/agentsOverlay.tsx`
- `src/components/billingOverlay.tsx`
- `src/components/modelPicker.tsx`
- `src/components/overlayPrimitives.tsx`
- `src/components/connectorsOverlay.tsx`
- `src/components/subscriptionOverlay.tsx`
- `src/__tests__/appChromeStatusRule.test.tsx`
- `src/__tests__/appChromeBlockedTimers.test.tsx`

_Importance: 4 · Confidence: 1_

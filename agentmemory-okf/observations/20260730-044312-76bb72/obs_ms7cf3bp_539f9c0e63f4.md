---
type: FileRead
title: ThemeSwitcher.tsx component rendering logic
description: Read lines 55-161 of the theme switcher component
resource: agentmemory://observation/obs_ms7cf3bp_539f9c0e63f4
tags: ["Theme switcher UI", "React component", "Mobile bottom sheet", "Dropdown portal", "Internationalization (i18n)", "fileread"]
timestamp: 2026-07-30T10:00:38.289817+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 3
confidence: 1
---
# Summary

The agent read the middle-to-end portion of ThemeSwitcher.tsx, revealing how the theme switcher UI is structured: a trigger button, a mobile bottom sheet, and a desktop dropdown with optional portal-based dropUp positioning. It delegates theme and font option rendering to ThemeSwitcherOptions and FontSection child components. This matters because it captures the core UI pattern for theme selection in the Hermes agent web application.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/web/src/components/ThemeSwitcher.tsx
- Lines read: 55-161 (offset 55, limit 120)
- Component renders a theme-switching Button with collapsed state support
- Mobile mode uses BottomSheet; desktop mode uses a dropdown, optionally portaled to document.body when dropUp
- Dropdown positioning uses getBoundingClientRect and dropUp offset logic relative to window.innerHeight
- Child components ThemeSwitcherOptions and FontSection are rendered inside both mobile and desktop variants
- Internationalization via t.theme?.title, t.theme?.switchTheme, and t.common.close
- useEffect attaches/removes a document mousedown event listener dependent on open, close, and useMobileSheet

## Concepts
- Theme switcher UI
- React component
- Mobile bottom sheet
- Dropdown portal
- Internationalization (i18n)

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/components/ThemeSwitcher.tsx`

_Importance: 3 · Confidence: 1_

---
type: discovery
title: Desktop Appearance and Theming Reference
description: Reviewing appearance-theming.md for Hermes Desktop
resource: agentmemory://observation/obs_mwz843nx_4833ee70cf61
tags: ["React theme system", "CSS custom properties", "localStorage persistence", "theme switching", "CLI skin engine", "discovery"]
timestamp: 2026-11-27T16:56:29.325911+00:00
source: agentmemory
session_id: local-19768e2df724332c0037199b046fc9408605be6500646fa6ed6503623977f40c
importance: 5
confidence: 1
---
# Summary

The user explored the documentation for the Hermes Desktop theming system. This reveals the file structure for theme implementation and the distinction between Desktop GUI themes and CLI/TUI skins.

## Facts
- Desktop themes are React-based and defined in apps/desktop/src/themes/
- Theme definitions: presets.ts (palette/typography), context.tsx (provider/persistence), styles.css (CSS variables)
- Available themes: nous (default), midnight, ember, mono, cyberpunk, slate
- Theme persistence uses localStorage with key 'hermes-dashboard-theme'
- CLI/TUI skins are separate from Desktop themes and managed in hermes_cli/skin_engine.py

## Concepts
- React theme system
- CSS custom properties
- localStorage persistence
- theme switching
- CLI skin engine

## Files
- `references/appearance-theming.md`
- `apps/desktop/src/themes/presets.ts`
- `apps/desktop/src/themes/context.tsx`
- `apps/desktop/src/styles.css`
- `hermes_cli/skin_engine.py`

_Importance: 5 · Confidence: 1_

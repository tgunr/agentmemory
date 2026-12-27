---
type: Search
title: Inspected statusbar item structure in use-statusbar-items.tsx
description: Grep of Hermes desktop app statusbar hook showing item IDs and composition logic
resource: agentmemory://observation/obs_mu9i18st_4bc1522cc93b
tags: ["statusbar items", "React hooks (useStatusbarItems, useMemo)", "TypeScript StatusbarItem interface", "desktop app UI layout", "search"]
timestamp: 2026-09-20T07:32:46.924595+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

A grep was run to map out how the Hermes desktop app assembles its statusbar items. The hook separates core left/right items from user-supplied extra items and concatenates them, which is useful for understanding where to register new statusbar widgets.

## Facts
- File: src/app/shell/hooks/use-statusbar-items.tsx in ~/.hermes/hermes-agent/apps/desktop
- StatusbarItem type imported from ../statusbar-controls; hook options interface includes extraLeftItems and extraRightItems (readonly StatusbarItem[])
- useStatusbarItems hook defined around line 93, returning { leftStatusbarItems, statusbarItems }
- Left core items include ids: command-center, gateway-switcher, profile-switcher, gateway-health, free-tier, workspace-cwd (sub-items copy-workspace-path, reveal-workspace-finder, reveal-workspace-sidebar), agents, cron, webhooks
- Right core items include ids: running-timer, context-usage, cache-hit-rate, tokens-per-second, session-timer, terminal
- Memoized version items: version-client (id 'version-client') and version-backend (id 'version-backend'); approval mode and system resources items come from separate hooks
- Composition: leftStatusbarItems = [...coreLeftStatusbarItems, ...extraLeftItems]; rightStatusbarItems = [...extraRightItems, ...coreRightStatusbarItems]

## Concepts
- statusbar items
- React hooks (useStatusbarItems, useMemo)
- TypeScript StatusbarItem interface
- desktop app UI layout

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 2 · Confidence: 1_

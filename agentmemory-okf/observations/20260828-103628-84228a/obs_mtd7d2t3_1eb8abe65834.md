---
type: file_edit
title: Restyle gateway switcher as labeled bordered chip above profile rail
description: apps/desktop/src/app/chat/sidebar/index.tsx
resource: agentmemory://observation/obs_mtd7d2t3_1eb8abe65834
tags: ["sidebar layout", "gateway switcher", "ConnectionSwitcher component", "UI affordance", "file_edit"]
timestamp: 2026-08-28T17:05:25.620506+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

The sidebar's gateway trigger was restyled from a compact icon-only pop-up into a clearly separated, labeled bordered chip pinned above the profile rail, with a divider beneath to distinguish gateway selection from profile selection. This improves discoverability of the gateway switcher at the cost of slightly more vertical space.

## Facts
- Replaced iconOnly ConnectionSwitcher with a full ConnectionSwitcher wrapped in a bordered rounded chip (border-(--ui-stroke-tertiary), bg-(--ui-control-surface-background))
- Added a bottom divider (border-b border-(--sidebar-edge-border)) below the switcher to visually separate gateway selection from profile rail
- Removed iconOnly prop so the gateway label is shown instead of an icon-only trigger
- Auto-hide behavior (single gateway) retained per comment

## Concepts
- sidebar layout
- gateway switcher
- ConnectionSwitcher component
- UI affordance

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 4 · Confidence: 1_

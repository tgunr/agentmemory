---
type: Search
title: Found switcher components using collapsed and dropUp props
description: grep search in App.tsx for dropUp/collapsed with theme/palette/switcher context
resource: agentmemory://observation/obs_ms7cf6do_0f3e8364eb22
tags: ["responsive navigation switcher components", "collapsed state prop", "dropUp positioning", "search"]
timestamp: 2026-07-30T10:00:42.248844+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 3
confidence: 1
---
# Summary

A grep command searched App.tsx for lines containing dropUp or collapsed, filtered for theme/palette/switcher keywords. It found three switcher components (ProfileSwitcher, ThemeSwitcher, LanguageSwitcher) that share the collapsed responsive prop, with ThemeSwitcher and LanguageSwitcher additionally using dropUp for upward positioning.

## Facts
- Line 641: ProfileSwitcher collapsed={isDesktopCollapsed}
- Line 723: ThemeSwitcher collapsed={isDesktopCollapsed} dropUp
- Line 731: LanguageSwitcher collapsed={isDesktopCollapsed} dropUp
- File searched: /Users/davec/.hermes/hermes-agent/web/src/App.tsx

## Concepts
- responsive navigation switcher components
- collapsed state prop
- dropUp positioning

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/App.tsx`

_Importance: 3 · Confidence: 1_

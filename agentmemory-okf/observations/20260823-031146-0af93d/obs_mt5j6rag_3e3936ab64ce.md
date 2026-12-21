---
type: FileRead
title: Read titlebar-controls.tsx tool definitions (offset 137)
description: Desktop app titlebar tool/button construction in React
resource: agentmemory://observation/obs_mt5j6rag_3e3936ab64ce
tags: ["titlebar controls", "React component state via store hooks", "positional sidebar toggles", "panesFlipped / flip panes layout", "haptics muting", "action registry keybind hints", "modifier-click reset shortcut", "i18n tooltip labels", "fileread"]
timestamp: 2026-08-23T08:14:16.741261+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 3
confidence: 1
---
# Summary

Reading the desktop app's titlebar controls component to understand how titlebar tools are declared and wired to store state, actions, and i18n labels. The key architectural detail is the positional left/right sidebar toggle model that stays correct when panes are flipped, plus the layout tool's mod-click reset affordance and the convention that tooltips derive keybind hints from the action registry.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/titlebar-controls.tsx, read lines 137-238 (limit 120, offset 137), output truncated.
- State read via store hooks: $sidebarOpen, $unreadSessionCount; unreadBadge = unreadCount > 0 ? unreadCount : undefined; unreadHint built from t.titlebar.unreadSessions(unreadBadge).
- toggleHaptics() triggers 'tap' when not muted, toggles hapticsMuted, then schedules triggerHaptic('success') via requestAnimationFrame when un-muting.
- Design comment: toggles are POSITIONAL — each button shows/hides everything on its physical side of the main zone so they stay correct through flips/rearranges; $sidebarOpen maps to left side, $fileBrowserOpen maps to right side; never shown as an active highlight, only show/hide affordances.
- leftEdge = {open: sidebarOpen, toggle: toggleSidebarOpen}; rightEdge = {open: fileBrowserOpen, toggle: toggleFileBrowserOpen}; labels switch between hideSidebar/showSidebar and hideRightSidebar/showRightSidebar.
- leftToolbarTools includes 'sidebar' tool (actionId 'view.toggleSidebar', icon layout-sidebar-left, badge shown only when not panesFlipped, label appends unreadHint only when not flipped), a 'flip-panes' tool (actionId 'view.flipPanes', icon arrow-swap, label t.titlebar.swapSidebarSides, calls togglePanesFlipped), then spreads ...leftTools.
- rightSidebarTool: actionId 'view.toggleRightSidebar', icon layout-sidebar-right, unread badge/hint shown only when panesFlipped is true; calls rightEdge.toggle.
- systemTools are static and pinned to the screen's right edge: 'layout' tool uses LayoutGlyph with modHeld (glyph morphs to reset form on hover + held ⌘/Ctrl); metaKey/ctrlKey click triggers triggerHaptic('warning') + resetLayoutTree(), otherwise triggerHaptic('open') + toggleLayoutEditMode(); title uses formatModifierToken('mod').
- 'hud' tool: actionId 'view.toggleHud', icon comment-discussion, label t.titlebar.enterHud, calls toggleHud(hudTargetSessionId()); intentionally no `title` because TitlebarToolButton passes `title` to TipKeybindLabel as a text override that would crowd out the keybind hint (e.g. ⌘⇧H) appended from the action registry.
- A third system tool begins with active: hapticsMuted and icon TitlebarIcon name starting "nam..." (truncated).

## Concepts
- titlebar controls
- React component state via store hooks
- positional sidebar toggles
- panesFlipped / flip panes layout
- haptics muting
- action registry keybind hints
- modifier-click reset shortcut
- i18n tooltip labels

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/titlebar-controls.tsx`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Search for sidebar/rail/panel component files in desktop app
description: Located relevant React components and tests under ~/.hermes/hermes-agent/apps/desktop/src
resource: agentmemory://observation/obs_msg56kz8_df0d04a8df89
tags: ["React component structure", "sidebar and right-rail layout", "panel components", "test coverage patterns", "filesystem search with find and grep", "commandrun"]
timestamp: 2026-08-05T13:47:59.531549+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 4
confidence: 1
---
# Summary

A filesystem search was run to locate sidebar, rail, and panel components in the desktop app source tree. The results reveal a modular layout with chat-sidebar/right-rail, right-sidebar terminal rail, shared UI primitives, and settings/shell panels, each with associated tests. This helps navigate the component architecture for future edits.

## Facts
- Command searched ~/.hermes/hermes-agent/apps/desktop/src for files matching *sidebar*, *rail*, or *panel*, excluding node_modules, returning head -30 results.
- Found app/chat/sidebar and app/chat/right-rail directories, plus app/right-sidebar and app/right-sidebar/terminal/rail.tsx.
- Shared UI primitive components/pane-shell/tree/renderer/tool-panel-close.tsx exists, and components/ui/sidebar.tsx is the likely sidebar component library.
- Settings panels include app/settings/toolset-config-panel.tsx, app/settings/memory/provider-config-panel.tsx, app/settings/terminal-backend-panel.tsx, and app/settings/computer-use-panel.tsx.
- Shell panels include app/shell/context-usage-panel.tsx, app/shell/gateway-menu-panel.tsx, app/shell/model-menu-panel.tsx, and app/shell/sidebar-label.tsx.
- Overlay/pane components include app/overlays/panel.tsx and components/pane-shell/tree/renderer/tool-panel-close.tsx with tool-panel-close.test.tsx.
- Several test files exist: toolset-config-panel.test.tsx, provider-config-panel.test.tsx, terminal-backend-panel.test.tsx, model-menu-panel.test.tsx, context-usage-panel.test.tsx, rail.test.tsx, panel.test.tsx, and store/sidebar-collapse-persistence.test.ts.

## Concepts
- React component structure
- sidebar and right-rail layout
- panel components
- test coverage patterns
- filesystem search with find and grep

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/components/ui/sidebar.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/right-rail`
- `~/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/terminal/rail.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/overlays/panel.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/sidebar-label.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/toolset-config-panel.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/memory/provider-config-panel.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/terminal-backend-panel.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/computer-use-panel.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/context-usage-panel.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/gateway-menu-panel.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/model-menu-panel.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/store/sidebar-collapse-persistence.test.ts`

_Importance: 4 · Confidence: 1_

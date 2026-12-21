---
type: CommandRun
title: Inspecting statusbar items hook for gateway/profile switchers
description: grep revealed gateway-switcher and ProfileSwitcher usage in use-statusbar-items.tsx
resource: agentmemory://observation/obs_muo0flsf_0d3be7f31894
tags: ["statusbar items hook", "gateway-switcher", "profile switcher", "commandrun"]
timestamp: 2026-09-30T11:16:36.492842+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

The user inspected the statusbar items hook to locate gateway-switcher and profile-switcher integration. The hook registers a 'gateway-switcher' statusbar item that renders StatusbarGatewaySwitcher, which wraps ConnectionSwitcher and redirects to the settings connections tab on connect. It also renders a compact ProfileSwitcher.

## Facts
- File inspected: ~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Imports ConnectionSwitcher from '@/app/chat/sidebar/connection-switcher' at line 5
- Imports ProfileSwitcher from '@/app/chat/sidebar/profile-dropdown-switcher' at line 6
- Statusbar section id 'gateway-switcher' defined at line 489, rendering StatusbarGatewaySwitcher at line 491
- ProfileSwitcher compact rendered at line 499
- StatusbarGatewaySwitcher component at line 787 renders ConnectionSwitcher compact and navigates to settings connections tab on connect

## Concepts
- statusbar items hook
- gateway-switcher
- profile switcher

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_

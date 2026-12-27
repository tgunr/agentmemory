---
type: file_edit
title: Removed StatusbarGatewaySwitcher component from use-statusbar-items hook
description: Patch deleted an inline React component that rendered a compact ConnectionSwitcher navigating to settings connections tab
resource: agentmemory://observation/obs_muo7zkkr_263c3a12dc95
tags: ["React component removal", "statusbar hook refactoring", "ConnectionSwitcher", "React Router navigation", "file_edit"]
timestamp: 2026-09-30T14:48:05.353327+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A patch edit removed the StatusbarGatewaySwitcher component from the use-statusbar-items.tsx hook file. The component previously provided a compact connection switcher that navigated to the settings connections tab via useNavigate. The hook now only returns leftStatusbarItems and statusbarItems.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Removed function StatusbarGatewaySwitcher which used useNavigate and rendered <ConnectionSwitcher compact onConnect={() => navigate(`${SETTINGS_ROUTE}?tab=connections`)} />
- Patch succeeded; diff shows removal of the function and trailing blank lines after the hook's return statement
- Lint was skipped because no linter exists for .tsx files

## Concepts
- React component removal
- statusbar hook refactoring
- ConnectionSwitcher
- React Router navigation

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_

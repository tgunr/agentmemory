---
type: FileRead
title: Read use-statusbar-items.tsx statusbar item composition hook
description: Desktop shell hook that assembles statusbar items from stores and UI panels
resource: agentmemory://observation/obs_mun47qm0_cb5277a584e3
tags: ["React hooks", "nanostores state management", "statusbar item composition", "desktop shell UI", "session state stores", "statusbar", "fileread"]
timestamp: 2026-09-29T20:14:41.776598+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

Reading the statusbar items hook for the Hermes desktop app revealed how statusbar entries are composed from a large set of nanostores (session, usage, subagents, updates, free tier, onboarding) and panel components. It serves as the central registry mapping runtime state to left/right statusbar items, with options for extra items and gateway state. The file content was truncated mid-interface definition.

## Facts
- File: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Imports switchers and panels: ConnectionSwitcher, ProfileSwitcher, ContextUsagePanel, GatewayMenuPanel, useApprovalModeStatusbarItem, useSystemResourcesStatusbarItem, useContextBreakdown
- Subscribes to many nanostores: $statusbarHiddenIds, $activeSessionId, $busy, $connection, $currentCwd, $currentUsage, $sessions, $sessionStartedAt, $turnStartedAt, $focusedRuntimeId, $focusedSessionState, $sessionTiles, $subagentsBySession, $gatewayRestarting, $updateStatus, $backendUpdateStatus, $desktopVersion, $freeTierStatus, $onboardingGate, $activeGatewayProfile, $projectTree, $paneVisible
- Uses helpers from '@/lib/statusbar': cacheHitLabel, contextBarLabel, tokensPerSecondLabel, usageContextLabel, LiveDuration; plus resolveVersionStatus, runtimeReadinessDisplay, resolveSessionTimerSince, displayPath/pathLeaf
- Actions include toggleTerminalPane, copyFilePath/revealFile/shouldOfferLocalReveal, openFreeTierSignIn, revealFileInTree, openUpdateOverlayFor
- Routes referenced: CRON_ROUTE, SETTINGS_ROUTE, WEBHOOKS_ROUTE from ../../routes; uses useNavigate from react-router
- Defines EMPTY_USAGE: UsageStats = { calls: 0, input: 0, output: 0, total: 0 }
- Defines interface StatusbarItemsOptions with agentsOpen, chatOpen, commandCenterOpen, extraLeftItems, extraRightItems, gatewayState, inferenceStatus, openAgents, openCommandCenterSectio... (truncated)
- Imports types StatusResponse, UsageStats from '@/types/hermes' and StatusbarItem from '../statusbar-controls'

## Concepts
- React hooks
- nanostores state management
- statusbar item composition
- desktop shell UI
- session state stores
- statusbar

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_

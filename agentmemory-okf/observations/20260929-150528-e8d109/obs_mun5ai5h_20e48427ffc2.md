---
type: FileRead
title: i18n types.ts profile and UI toggle field definitions
description: Inspected /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts
resource: agentmemory://observation/obs_mun5ai5h_20e48427ffc2
tags: ["i18n type definitions", "profile management labels", "UI toggle labels", "fileread"]
timestamp: 2026-09-29T20:44:50.401498+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

Read two ranges of the i18n type definitions file to inspect the typed string keys used for profile management and UI toggle/status labels. The profile section covers fleet and device-switching copy, while the toggle section covers terminal, token, workspace, agent, cron, webhook, and starmap labels.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts
- Profile section defines fields: newProfile, importProfile, exportProfile, exportMenu, imported, exported, failedImport, failedExport, allProfiles, showAllProfiles, switchToProfile(name), switchToConnection(name), switchConnectionFailed(name), manageProfiles, connectGateway, and a nested fleet object
- Nested fleet object defines: allOnGateway, gateway(gateway), gatewayUnreachable(gateway), onGateway(name, gateway), switchTo(name, gateway), deleteOn(gateway), localDevice, switchDeviceTitle, switchDeviceDesc, switchDeviceConfirm, installDeviceTitle, installDeviceDesc
- UI toggle section defines: toggleTerminal, toggleTokensPerSecond, toggleVersion, toggleFreeTier, toggleWorkspace, toggleProject, cacheHitRateTitle, tokensPerSecondTitle, agents, closeAgents, openAgents, subagents(count), failed(count), running(count), cron, openCron, webhooks, openWebhooks, starmap, openStarmap, turnRunning, contextUsage, systemResources

## Concepts
- i18n type definitions
- profile management labels
- UI toggle labels

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_

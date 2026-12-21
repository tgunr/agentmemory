---
type: CommandRun
title: Read model API client and settings refresh logic
description: Inspected desktop app files for model info/options and settings refresh behavior
resource: agentmemory://observation/obs_mxm9ki5x_d2570a21664c
tags: ["TypeScript API client", "request timeout degradation", "Promise.allSettled", "model settings UI", "profile scoping", "code skew restart", "commandrun"]
timestamp: 2026-12-13T19:55:56.277610+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

The inspection showed how the desktop model settings page independently fetches model metadata and configuration-backed model lists so a slow or hung provider probe cannot block every section. The 5-second client-side /api/model/info timeout and Promise.allSettled pattern are the key resilience details for model configuration UI.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop and read src/api/models.ts lines 1-60 plus src/app/settings/model-settings.tsx lines 840-880.
- src/api/models.ts defines MODEL_INFO_REQUEST_TIMEOUT_MS as 5_000 because /api/model/info probes the configured provider and an unreachable provider must not block Model Settings.
- getGlobalModelInfo uses capabilityScoped(profile), path /api/model/info, and the 5_000 ms timeout; getUsageAnalytics defaults days to 30 and calls /api/analytics/usage with a floored days parameter.
- getGlobalModelOptions accepts refresh, pickerUsage, includeUnconfigured, and explicitOnly options and maps them to query params; explicitOnly defaults to enabled when not false.
- The settings refresh uses Promise.allSettled for model info, model options, auxiliary models, and MOA models, guards results against a stale profileEpoch, and surfaces per-call failures and code-skew restart state separately.

## Concepts
- TypeScript API client
- request timeout degradation
- Promise.allSettled
- model settings UI
- profile scoping
- code skew restart

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/api/models.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/model-settings.tsx`

_Importance: 5 · Confidence: 1_

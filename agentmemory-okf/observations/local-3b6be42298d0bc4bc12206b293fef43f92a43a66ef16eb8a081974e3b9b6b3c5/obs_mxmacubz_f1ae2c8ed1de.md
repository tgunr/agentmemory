---
type: CommandRun
title: Inspected cloud-auth-errors.ts and searched for not-found/passive patterns
description: Hermes desktop app, ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mxmacubz_f1ae2c8ed1de
tags: ["cloud auth error verdicts", "passive event listeners", "IPC not-found sentinel", "commandrun"]
timestamp: 2026-12-13T20:17:58.415755+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Ran a terminal inspection of the cloud auth error module and searched the codebase for 'not-found' IPC sentinel usage and passive event listener patterns. The cloud-auth-errors.ts file establishes the two canonical cloud auth verdicts (needsCloudLogin and cloudAgentAccessLost) shared across cloud surfaces. Passive listeners exist in src/ UI code but none were found in electron/ main process files outside the excluded assertions.

## Facts
- electron/cloud-auth-errors.ts defines CloudLoginRequiredError (needsCloudLogin: true) and CloudAgentAccessLostError (cloudAgentAccessLost: true) tagged Error types
- File imports ipcNotFound, ipcOk, cloudSignInIpcSentinel from '../../shared/src/cloud-signin-ipc' and isExpectedApiNotFound from './api-expected-404'
- Message constants include CLOUD_NOT_SIGNED_IN_LEAD, CLOUD_SESSION_EXPIRED_LEAD, CLOUD_AGENT_ACCESS_LOST_MESSAGE, CLOUD_EXCHANGE_RATE_LIMITED_MESSAGE, CLOUD_DISCOVERY_UNAVAILABLE_MESSAGE
- Grep for 'not-found' (single/double quoted) in src/ excluding tests returned no results
- Passive event listeners found in src/: catalog-arc.ts:112 (scroll, capture+passive), portal-reveal.ts:60 (wheel, once+passive), simplified-agent-list.tsx:196-197 (scroll/wheel passive)
- Grep for 'passive' in electron/*.ts excluding tests, 1506, and assertNotPassive returned no results

## Concepts
- cloud auth error verdicts
- passive event listeners
- IPC not-found sentinel

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/cloud-auth-errors.ts`

_Importance: 5 · Confidence: 1_

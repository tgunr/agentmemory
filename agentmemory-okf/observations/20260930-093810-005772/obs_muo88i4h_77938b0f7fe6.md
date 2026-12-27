---
type: file_edit
title: Add $showAllProfiles reset to session context rail test setup
description: Patch to /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx
resource: agentmemory://observation/obs_muo88i4h_77938b0f7fe6
tags: ["Svelte stores", "test setup reset", "session context rail", "DOM testing", "file_edit"]
timestamp: 2026-09-30T14:55:02.078281+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

A one-line patch was applied to a DOM test setup block to reset the $showAllProfiles store to false before running session context rail tests. This ensures profile visibility state does not leak between test cases.

## Facts
- Edited file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx
- Inserted $showAllProfiles.set(false) between $activeGatewayProfile.set('default') and $projectScope.set('all') in the test setup/reset block.
- Old string was "$activeGatewayProfile.set('default')\n  $projectScope.set('all')"; new string includes the added $showAllProfiles.set(false) line.
- Patch reported success: true; lint was skipped because no linter exists for .tsx files.

## Concepts
- Svelte stores
- test setup reset
- session context rail
- DOM testing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx`

_Importance: 3 · Confidence: 1_

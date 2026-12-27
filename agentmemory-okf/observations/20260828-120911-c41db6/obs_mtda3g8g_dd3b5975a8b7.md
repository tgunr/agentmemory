---
type: FileRead
title: Read profile.ts gateway activation code (lines 584+)
description: Desktop app store/profile.ts — openGatewayAgent and ensureGatewayAgent
resource: agentmemory://observation/obs_mtda3g8g_dd3b5975a8b7
tags: ["gateway activation", "shared mutex serialization", "two-phase source switch", "AbortSignal", "profile management", "fileread"]
timestamp: 2026-08-28T18:21:55.308947+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Read the tail of profile.ts covering gateway agent activation helpers. These implement connection-scoped agent gateway activation with a shared mutex, abort support, and a beforeActivate commit hook for two-phase source switching. The code guards against out-of-order writes and stale backend routing referenced in issues #46651 and #93937.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts
- openGatewayAgent(connectionId, profile) trims connectionId, returns early if empty, else calls openGatewayForAgent with normalized profile key and activationLease: true
- ensureGatewayAgent(connectionId, profile, { beforeActivate, signal }) normalizes profile key; null/empty connection falls through to ensureGatewayProfile(target)
- ensureGatewayAgent serializes via shared gatewaySwitch mutex with a while loop that awaits settled switches, then checks signal?.aborted
- EnsureGatewayAgentOptions has beforeActivate callback (returns boolean) and signal AbortSignal for revoking activation rights
- releaseWhenAborted wraps a promise to resolve on abort, reject on error, clean up listeners
- Comments reference issues #46651 (stale backend routing) and #93937 (two-phase source switch commit hook)
- Activation updates $activeGatewayProfile and resyncs $connection; gatewaySwitch mutex shared with profile switches

## Concepts
- gateway activation
- shared mutex serialization
- two-phase source switch
- AbortSignal
- profile management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`

_Importance: 5 · Confidence: 1_

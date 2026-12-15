---
type: Search
title: Trace usage of 'primary' in connection store and components
description: Searching for connection descriptor and ID usage patterns
resource: agentmemory://observation/obs_mvwzfyht_94576f45ed4b
tags: ["connection registry", "primary connection descriptor", "gateway boot sequence", "state management", "search"]
timestamp: 2026-10-31T22:38:31.262480+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

The agent performed a grep search to understand how the concept of a "primary" connection is architected. It identified that the central state is maintained in `src/store/connections.ts` and propagated via `primaryConnectionId` through hooks and plugin data structures.

## Facts
- src/store/connections.ts manages a `registry.primary` connection descriptor.
- The registry handles primary gateway boot and connection timeouts.
- `primaryConnectionId` is a key field used in `unserved-profiles.tsx`, `use-gateway-boot.ts`, and `hermes-bots/data.ts`.
- The connection logic supports different launch modes (e.g., 'last-used') and remote primary selection.

## Concepts
- connection registry
- primary connection descriptor
- gateway boot sequence
- state management

## Files
- `src/store/connections.ts`
- `src/app/chat/sidebar/unserved-profiles.tsx`
- `src/app/gateway/hooks/use-gateway-boot.ts`
- `src/plugins/hermes-bots/data.ts`

_Importance: 5 · Confidence: 1_

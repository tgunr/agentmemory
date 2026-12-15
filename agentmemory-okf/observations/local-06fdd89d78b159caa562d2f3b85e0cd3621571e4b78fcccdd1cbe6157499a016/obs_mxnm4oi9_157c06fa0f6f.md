---
type: CommandRun
title: Inspect backend singleton and passive spawn guards
description: Investigating local backend enforcement and passive read logic
resource: agentmemory://observation/obs_mxnm4oi9_157c06fa0f6f
tags: ["backend singleton", "passive read", "cold-start prevention", "process pooling", "commandrun"]
timestamp: 2026-12-14T18:35:19.185789+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 5
confidence: 1
---
# Summary

The user ran a combined command to read the implementation of the backend singleton and grep for specific error/assertion patterns. This helps identify how the system enforces single backend instances and how passive reads are restricted from cold-starting processes.

## Facts
- The file `electron/host-backend-singleton.ts` contains `assertNoSecondLocalBackend` to prevent multiple local backend spawns.
- The function `assertNotPassiveSpawn` throws an error if a passive read attempt occurs without a warm backend.
- `electron/main.ts` uses `assertNotPassiveSpawn` at multiple locations (lines 9876, 10024, 10093).
- A `SecondLocalBackendError` is thrown when `sharesHostBackend` is true.

## Concepts
- backend singleton
- passive read
- cold-start prevention
- process pooling

## Files
- `electron/host-backend-singleton.ts`
- `electron/main.ts`

_Importance: 5 · Confidence: 1_

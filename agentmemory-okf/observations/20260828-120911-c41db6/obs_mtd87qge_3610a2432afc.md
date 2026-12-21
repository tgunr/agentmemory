---
type: Search
title: Search sanitizeConnectionsRegistry and status checks in electron TS files
description: Broad pattern search across /Users/davec/.hermes/hermes-agent/apps/desktop/electron, results truncated at 241 matches
resource: agentmemory://observation/obs_mtd87qge_3610a2432afc
tags: ["TypeScript search patterns", "Electron main process", "backend gating", "health endpoint error classification", "git review status filtering", "concurrency-limited async loops", "search"]
timestamp: 2026-08-28T17:29:15.947301+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

A broad search for sanitizeConnectionsRegistry and related status/kind checks returned 241 matches across the Electron app source, but the payload was truncated. The visible hits show backend gating, health-endpoint error classification, and git review status filtering. Further results require narrowing the pattern or using offset=50.

## Facts
- Search matched 241 total results but output was truncated, showing only first-run-setup-gate.ts, backend-health.test.ts, and git-review-ops.ts.
- first-run-setup-gate.ts lines 60-61 define shouldGate, gating when backend.kind === 'bootstrap-needed' and localBootstrapConfirmed is false; waiter logic returns a promise or continue-local.
- backend-health.test.ts covers isMissingHealthEndpointError behavior for 404 and HTML responses, and distinguishes error.kind === 'superseded' after abort.
- git-review-ops.ts fillUntrackedCounts filters files where file.status equals '?' with added and removed both 0, then computes insertions with concurrency UNTRACKED_LINE_COUNT_CONCURRENCY.

## Concepts
- TypeScript search patterns
- Electron main process
- backend gating
- health endpoint error classification
- git review status filtering
- concurrency-limited async loops

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/first-run-setup-gate.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/backend-health.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/git-review-ops.ts`

_Importance: 3 · Confidence: 1_

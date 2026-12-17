---
type: FileRead
title: Read use-session-list-actions.ts code snippet
description: Inspecting session refreshing and fetching logic
resource: agentmemory://observation/obs_mvwrjju2_00b73fda1c69
tags: ["stale-while-revalidate", "epoch-based invalidation", "batched requests", "React hooks", "concurrency control", "fileread"]
timestamp: 2026-10-31T18:57:21.958384+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

The agent read a specific range of `use-session-list-actions.ts` to understand how the session sidebar handles stale data, gateway activation epochs, and batched profile fetching. This helps in understanding the concurrency and consistency model for the session list.

## Facts
- The logic uses a `requestId` and `refreshSessionsRequestRef` to ensure only the latest request updates state (`owns()` check).
- `showLoading` is only set to true if the current session list is empty to avoid unnecessary skeleton flickering.
- The implementation handles "gateway activation" via an `activationEpoch` to invalidate stale fetch results during profile/gateway switches.
- `listSidebarSessions` is used to fetch batched data for recents, cron, and messaging sections across profiles.

## Concepts
- stale-while-revalidate
- epoch-based invalidation
- batched requests
- React hooks
- concurrency control

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts`

_Importance: 5 · Confidence: 1_

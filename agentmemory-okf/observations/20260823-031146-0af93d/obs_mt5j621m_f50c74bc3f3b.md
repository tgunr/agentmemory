---
type: FileRead
title: Read session-unread.ts
description: Exploring persistence logic for unread session indicators
resource: agentmemory://observation/obs_mt5j621m_f50c74bc3f3b
tags: ["persistent state", "profile scoping", "watermark pattern", "durable ID", "session state management", "fileread"]
timestamp: 2026-08-23T08:13:44.021625+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 5
confidence: 1
---
# Summary

The developer is inspecting how the application persists unread session states across restarts. The implementation uses profile-scoped watermarks and explicit markers to ensure the "unread" UI state remains consistent even after auto-compression or app restarts.

## Facts
- The file implements the "finished — unread" green dot logic via two persisted records: Seen Watermarks and Explicit Markers.
- Data is bucketed BY PROFILE using `normalizeProfileKey` to prevent cross-profile state leakage.
- `$sessionSeenCounts` stores the last acknowledged `message_count` per profile and durable ID (`sessionPinId`).
- `$unreadFinishedMarkers` stores session IDs flagged by the live busy→idle edge to ensure state survives restarts.
- Watermarks are used for chat and cron rows, while messaging rows rely on explicit markers to avoid false positives from inbound human messages.

## Concepts
- persistent state
- profile scoping
- watermark pattern
- durable ID
- session state management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-unread.ts`

_Importance: 5 · Confidence: 1_

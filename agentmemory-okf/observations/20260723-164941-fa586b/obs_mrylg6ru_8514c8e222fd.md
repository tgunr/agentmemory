---
type: FileRead
title: Read desktop-controller.tsx polling constants and session hashing
description: Lines 140-169 of 1368 in the Hermes desktop controller component
resource: agentmemory://observation/obs_mrylg6ru_8514c8e222fd
tags: ["polling intervals / background sync", "desktop controller React TSX", "FNV-1a hash / string signature change detection", "session lineage root matching", "messaging gateway vs websocket chat", "fileread"]
timestamp: 2026-07-24T07:03:30.364863+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 2
confidence: 1
---
# Summary

The reader inspected the Hermes desktop controller component to understand how the UI keeps in sync with background processes: cron jobs are written by the desktop backend scheduler tick and messaging turns by a background gateway, so both use bounded polling while the app is visible. The code also defines lineage-aware session ID matching and a hash-based signature over session messages for change detection.

## Facts
- CRON_POLL_INTERVAL_MS = 30_000: polls the bounded cron-job session list while app is open and visible so new cron runs from the desktop backend scheduler tick surface promptly instead of waiting for manual refreshSessions().
- MESSAGING_POLL_INTERVAL_MS = 10_000 and ACTIVE_MESSAGING_SESSION_POLL_INTERVAL_MS = 5_000: messaging-platform turns (WeChat, Telegram, Discord, etc.) are written by the background gateway, not the desktop websocket that drives local chats, so the bounded messaging slice is polled while visible.
- sessionMatchesStoredId(session, id) returns true when session.id === id or session._lineage_root_id === id, supporting lineage-root matching.
- hashString implements a 32-bit FNV-style hash (offset basis 2166136261, prime 16777619, Math.imul, charCodeAt loop) returning unsigned int.
- sessionMessagesSignature(messages: SessionMessage[]) hashes messages to a string signature, used for change detection.
- File has 1368 total lines / 49638 bytes; read was truncated at line 169 with hint to use offset=170.

## Concepts
- polling intervals / background sync
- desktop controller React TSX
- FNV-1a hash / string signature change detection
- session lineage root matching
- messaging gateway vs websocket chat

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 2 · Confidence: 1_

---
type: Search
title: Searched kanban docs for Desktop/restart/survive references
description: Search for Desktop app, quit, restart gateway, and survive patterns in kanban.md
resource: agentmemory://observation/obs_muqjjlpq_517271d26176
tags: ["Kanban board persistence", "Desktop app notifications", "Subscription survival across task states", "ゲートウェイ購読 (gateway subscription)", "search"]
timestamp: 2026-10-02T05:47:08.075980+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 4
confidence: 1
---
# Summary

Searched the Kanban user guide for references to Desktop app behavior, restart survival, and quit/gateway patterns. Found 14 matches describing desktop notifications, board switching, restart resilience, and subscription persistence across done/archived states. The results establish that desktop notifications are ephemeral (not replayed on relaunch) while gateway subscriptions provide delivery that survives app closure.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/website/docs/user-guide/features/kanban.md
- Pattern matched 14 occurrences across lines 120, 244, 246, 252, 349, 428, 436, 441, 808, 836, 1114, 1243, 1245, 1247
- Kanban is recommended when work needs to survive restarts
- Desktop Kanban plugin displays boards but does not grant chat agent capabilities
- Desktop notifications fire only while the app is running with the Kanban plugin enabled
- Subscriptions survive task reaching done and are removed on archived
- Completion marker survives each unblock, resetting only on successful complete

## Concepts
- Kanban board persistence
- Desktop app notifications
- Subscription survival across task states
- ゲートウェイ購読 (gateway subscription)

## Files
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/features/kanban.md`

_Importance: 4 · Confidence: 1_

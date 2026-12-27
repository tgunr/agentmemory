---
type: CommandRun
title: Inspect JSON export structure for conversation and message fields
description: Explored /tmp/abacus-export/full/8c5cbe314_100885d42d.json
resource: agentmemory://observation/obs_mti8lwgz_a184e95c30cf
tags: ["JSON schema inspection", "conversation export", "commandrun"]
timestamp: 2026-09-01T05:39:07.806990+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 2
confidence: 1
---
# Summary

A Python inspection of an Abacus conversation export revealed the schema: conversation metadata uses createdAt while individual messages use timestamp. This clarifies which field to read for per-message timing during export processing.

## Facts
- Conversation-level fields include createdAt, lastEventCreatedAt, history, totalEvents, firstVisibleEventIndex, segments via messages
- Message-level fields include timestamp (not createdAt), messageIndex, role, text, segments, modelVersion, regenerateAttempt, docInfos, inputParams
- Conversation createdAt is 2026-02-13T14:14:07+00:00; messages use timestamp field instead of createdAt

## Concepts
- JSON schema inspection
- conversation export

## Files
- `/tmp/abacus-export/full/8c5cbe314_100885d42d.json`

_Importance: 2 · Confidence: 1_

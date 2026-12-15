---
type: Error
title: Memory replacement failed due to capacity
description: Attempted to update email-inbox-triage constraints
resource: agentmemory://observation/obs_mt6x50bz_9479f6c3e3c4
tags: ["memory management", "headless automation constraints", "apple-mcp", "IMAP integration", "error"]
timestamp: 2026-08-24T07:32:35.944604+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260824_023008
importance: 5
confidence: 1
---
# Summary

The agent attempted to update the memory with critical constraints regarding email triage automation and the unreliability of apple-mcp in headless/locked states. The operation failed because the total memory size exceeds the 4,096 character limit.

## Facts
- Proposed update: apple-mcp fails during Mac screen lock; himalaya (IMAP) or Gmail API must be used for scheduled triage.
- Error: Replacement would exceed memory limit (4,391/4,096 chars).
- Action required: Shorten new content or remove stale entries to make room.

## Concepts
- memory management
- headless automation constraints
- apple-mcp
- IMAP integration

## Files
- `memory`

_Importance: 5 · Confidence: 1_

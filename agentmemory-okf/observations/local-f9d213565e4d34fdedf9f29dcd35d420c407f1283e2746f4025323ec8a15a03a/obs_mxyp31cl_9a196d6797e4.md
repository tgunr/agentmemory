---
type: Error
title: Browser vault fill operation failed
description: post_tool_call hook returned is_error=true for browser_vault fill
resource: agentmemory://observation/obs_mxyp31cl_9a196d6797e4
tags: ["browser_vault", "preview_unavailable", "secure vault operation", "error"]
timestamp: 2026-12-22T12:43:29.301709+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The browser_vault tool attempted a fill operation on handle vault_1806964de35e but failed after 15.7 seconds with error_type preview_unavailable. The error indicates the in-app browser page could not complete the secure vault operation and instructs the user to keep the chat and login page open in an updated Hermes Desktop before retrying.

## Facts
- Tool: browser_vault, action: fill, handle: vault_1806964de35e
- Error type: preview_unavailable, duration: 15706 ms
- Task ID: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
- Tool call ID: call_252d317982aba7063614a9be
- Retry guidance: keep chat and login page open in updated Hermes Desktop, then retry

## Concepts
- browser_vault
- preview_unavailable
- secure vault operation

_Importance: 4 · Confidence: 1_

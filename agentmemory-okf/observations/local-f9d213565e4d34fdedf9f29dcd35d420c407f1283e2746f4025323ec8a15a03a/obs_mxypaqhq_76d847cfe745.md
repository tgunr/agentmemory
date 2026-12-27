---
type: Error
title: Browser vault fill refused due to origin mismatch
description: browser_vault fill action failed on handle vault_252e1549093d
resource: agentmemory://observation/obs_mxypaqhq_76d847cfe745
tags: ["browser vault", "origin mismatch", "credential origin binding", "error"]
timestamp: 2026-12-22T12:49:28.478600+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The browser_vault fill tool refused to execute because the current page origin (https://accounts.google.com) does not match the credential's bound origin (https://rsync.net). Vault fills only run on the exact origin(s) where the credential was saved, preventing cross-origin credential exposure.

## Facts
- Tool: browser_vault, action: fill, handle: vault_252e1549093d, target: preview
- Current page origin: https://accounts.google.com
- Vault item bound origin: https://rsync.net
- Error type: origin_mismatch, is_error: true, status: error
- Task ID: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
- Tool call ID: call_2d03e0e5f7880694bd80f15a

## Concepts
- browser vault
- origin mismatch
- credential origin binding

_Importance: 5 · Confidence: 1_

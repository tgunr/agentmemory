---
type: Error
title: browser_vault enter_code failed: no one-time-code field
description: Vault code entry on preview target returned no_code_field error
resource: agentmemory://observation/obs_mxyp9fn5_85e34e468bb3
tags: ["browser automation", "one-time code entry", "passkey / hardware key authentication", "MFA / vault authentication", "error"]
timestamp: 2026-12-22T12:48:27.761010+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The browser_vault tool attempted to enter a one-time code but the target page had no code input field. The error suggests the site may be requesting passkey, hardware key, or mobile app approval instead, requiring user interaction on their device before the page advances.

## Facts
- Tool: browser_vault, action: enter_code, handle: vault_1806964de35e, target: preview
- Error type: no_code_field; no one-time-code field present on current page
- Site may require passkey, hardware key, or app approval tap instead
- Duration: 448 ms; task_id and turn_id logged for tracing

## Concepts
- browser automation
- one-time code entry
- passkey / hardware key authentication
- MFA / vault authentication

_Importance: 4 · Confidence: 1_

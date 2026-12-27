---
type: Error
title: Browser vault enter_code blocked by origin mismatch
description: Credential handle vault_1806964de35e bound to accounts.google.com refused on www.youtube.com
resource: agentmemory://observation/obs_mxypdu9r_860bc3b3fead
tags: ["browser vault", "origin mismatch", "credential origin binding", "error"]
timestamp: 2026-12-22T12:51:53.343995+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The browser_vault enter_code action failed because the saved credential is bound to https://accounts.google.com but the active page is https://www.youtube.com, triggering an origin_mismatch refusal. The vault only auto-fills on the exact origin(s) where the credential was saved. The suggested next step is to call enter_code without a handle so the user is prompted manually.

## Facts
- Tool: browser_vault, action: enter_code, handle: vault_1806964de35e, target: preview
- Error type: origin_mismatch; status: error; duration: 290ms
- Current page origin: https://www.youtube.com
- Vault item bound origin(s): https://accounts.google.com
- Task ID: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a; Tool call ID: call_5f44e241fd647115697312c9

## Concepts
- browser vault
- origin mismatch
- credential origin binding

_Importance: 4 · Confidence: 1_

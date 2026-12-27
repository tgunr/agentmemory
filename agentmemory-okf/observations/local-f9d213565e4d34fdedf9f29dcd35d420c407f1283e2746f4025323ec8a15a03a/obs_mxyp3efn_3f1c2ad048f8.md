---
type: CommandRun
title: browser_vault fill failed: page origin undetermined
description: Credential fill attempted before navigating to login page
resource: agentmemory://observation/obs_mxyp3efn_3f1c2ad048f8
tags: ["browser automation", "credential vault", "page origin detection", "commandrun"]
timestamp: 2026-12-22T12:43:46.259533+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

A browser_vault fill action targeting handle vault_1806964de35e failed because the browser was not on a login page, preventing page origin detection. The credential vault requires navigation to a login page before it can fill credentials. The call took 316ms and returned an error status.

## Facts
- Tool: browser_vault, action: fill, handle: vault_1806964de35e, target: browser
- Error: Could not determine the current page origin. Navigate to the login page first.
- Status: error, is_error: true, duration_ms: 316
- task_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
- tool_call_id: call_643776441a42d6f9398f20f1

## Concepts
- browser automation
- credential vault
- page origin detection

_Importance: 4 · Confidence: 1_

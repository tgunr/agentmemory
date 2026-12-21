---
type: CommandRun
title: browser_vault_save_login failed: no login page open
description: post_tool_call hook, label "Apple ID"
resource: agentmemory://observation/obs_mue0zx9b_1b8da081cdd8
tags: ["browser vault", "credential saving", "origin-bound login storage", "commandrun"]
timestamp: 2026-09-23T11:34:42.716056+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 3
confidence: 1
---
# Summary

The browser_vault_save_login tool was invoked with label "Apple ID" but failed because no site login page was currently open. The vault requires the user to navigate to the actual login page first, since credentials are saved bound to that page's origin.

## Facts
- Tool: browser_vault_save_login with input label "Apple ID"
- Result: success=false
- Error message: "Open the site's login page first; the login is saved for that page's origin."
- Saved credentials are bound to the page's origin; user must be on the login page first

## Concepts
- browser vault
- credential saving
- origin-bound login storage

_Importance: 3 · Confidence: 1_

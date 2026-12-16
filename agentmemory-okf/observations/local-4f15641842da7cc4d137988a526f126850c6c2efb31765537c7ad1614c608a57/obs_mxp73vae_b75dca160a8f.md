---
type: file_edit
title: Update browser-authentication skill instructions
description: Refining automation protocols for authentication flows
resource: agentmemory://observation/obs_mxp73vae_b75dca160a8f
tags: ["browser automation", "2FA handling", "state management", "Chromium profile management", "authentication flow", "file_edit"]
timestamp: 2026-12-15T21:10:19.430301+00:00
source: agentmemory
session_id: local-4f15641842da7cc4d137988a526f126850c6c2efb31765537c7ad1614c608a57
importance: 7
confidence: 1
---
# Summary

The 'browser-authentication' skill instructions were patched to improve reliability during authentication. These changes focus on managing 2FA state, handling tab lifecycles, and ensuring the correct browser profile is used for authenticated sessions.

## Facts
- Automation browser must run in the background; avoid instructing users to click elements unless it is a 2FA/password prompt.
- Added requirement to trigger `browser_vault_save_login` at the password step.
- New protocol for 2FA: poll `location.href` instead of navigating away while a challenge is pending.
- If a flow is abandoned, use `new_tab` with `about:blank` to restart rather than reusing a dead tab.
- Instruction added to verify Chromium is used for real-profile browsing to avoid silent profile fallbacks.

## Concepts
- browser automation
- 2FA handling
- state management
- Chromium profile management
- authentication flow

## Files
- `browser-authentication`

_Importance: 7 · Confidence: 1_

---
type: Observation
title: Browser vault has no saved logins
description: Listing returned an empty vault with Bitwarden locked.
resource: agentmemory://observation/obs_mudygs02_7ab57f117dc2
tags: ["browser vault", "saved logins", "Bitwarden", "password management", "observation"]
timestamp: 2026-09-23T10:23:50.207793+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 1
confidence: 1
---
# Summary

The browser vault listing returned no saved logins, so there are no existing credentials available for browser automation. Bitwarden is present but locked, and credential handling must follow the vault's save-login guidance without handling passwords directly.

## Facts
- browser_vault_list succeeded and returned an empty items array.
- No saved logins are available in the browser vault.
- The vault reports a locked Bitwarden backend with unlock action browser_vault_unlock.
- Guidance says to use browser_vault_save_login on a login page to ask the user to save credentials, never type a password or ask for one in chat.

## Concepts
- browser vault
- saved logins
- Bitwarden
- password management

_Importance: 1 · Confidence: 1_

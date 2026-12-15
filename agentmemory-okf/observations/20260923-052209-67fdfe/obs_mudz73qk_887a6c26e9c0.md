---
type: Error
title: Failed to save credentials to browser vault
description: Attempted to save 'Medium' login without an active login page
resource: agentmemory://observation/obs_mudz73qk_887a6c26e9c0
tags: ["browser automation", "credential management", "origin-based authentication", "error"]
timestamp: 2026-09-23T10:44:18.472228+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 3
confidence: 1
---
# Summary

The attempt to save credentials for 'Medium' failed because the browser was not currently on the site's login page. The vault requires an active origin to map the credentials correctly.

## Facts
- Tool: browser_vault_save_login
- Error: Login cannot be saved unless the site's login page is currently open
- Context: The tool requires an active origin/page context to associate credentials

## Concepts
- browser automation
- credential management
- origin-based authentication

_Importance: 3 · Confidence: 1_

---
type: Error
title: Browser vault login save failed: login page not open
description: Attempt to save "Apple ID" credentials without the site's login page being open
resource: agentmemory://observation/obs_mue0t82r_5763cf3efafd
tags: ["browser vault", "login credential saving", "origin-bound credentials", "error"]
timestamp: 2026-09-23T11:29:30.143614+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 2
confidence: 1
---
# Summary

An attempt was made to save an Apple ID login to the browser vault, but the operation failed because the relevant site login page was not open. The vault associates saved logins with the page origin, so the login page must be visited first. This suggests the save workflow should navigate to the site's login page before retrying.

## Facts
- Tool called was browser_vault_save_login with label "Apple ID".
- The call returned success: false.
- Error message: "Open the site's login page first; the login is saved for that page's origin."
- The vault requires the target site's login page to be open before saving, because credentials are bound to that origin.

## Concepts
- browser vault
- login credential saving
- origin-bound credentials

_Importance: 2 · Confidence: 1_

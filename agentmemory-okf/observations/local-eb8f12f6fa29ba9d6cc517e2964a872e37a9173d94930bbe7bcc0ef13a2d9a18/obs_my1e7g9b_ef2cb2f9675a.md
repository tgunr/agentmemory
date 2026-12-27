---
type: discovery
title: Browser vault lists 4 available login credentials
description: Local vault contains logins for auth.araglegal.com, rsync.net, Google, and YouTube
resource: agentmemory://observation/obs_my1e7g9b_ef2cb2f9675a
tags: ["browser vault", "credential management", "automated login", "discovery"]
timestamp: 2026-12-24T10:02:17.999186+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The browser_vault list action returned four available login entries across two Google-account-backed services plus auth.araglegal.com and rsync.net. These handles can be used for automated sign-in flows; no passwords or tokens were exposed in the listing.

## Facts
- vault handle vault_ec5b37d77779: label "auth.araglegal.com", origin https://auth.araglegal.com, identifier davec@mac.com (email), available
- vault handle vault_252e1549093d: label "rsync.net", origin https://rsync.net, identifier fm1865b (username), available
- vault handle vault_a81ddf4a7d04: label "Google (carltontc.com)", origin https://accounts.google.com, identifier davec@carltontc.com (email), available
- vault handle vault_1806964de35e: label "YouTube", origin https://accounts.google.com, identifier davec@carltontc.com (email), available
- All 4 items use the local backend and kind "login"; no errors reported

## Concepts
- browser vault
- credential management
- automated login

_Importance: 3 · Confidence: 1_

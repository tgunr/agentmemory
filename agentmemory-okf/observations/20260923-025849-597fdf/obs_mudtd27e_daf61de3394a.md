---
type: discovery
title: MCTX jail inmate lookup endpoints discovered
description: Reconnaissance of jailroster.mctx.org and sheriff division page
resource: agentmemory://observation/obs_mudtd27e_daf61de3394a
tags: ["web endpoint discovery", "inmate lookup system", "auth form reconnaissance", "jailroster.mctx.org", "discovery"]
timestamp: 2026-09-23T08:00:58.727974+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Fetched the MCTX jail roster homepage and sheriff's jail division page to map the inmate lookup system. Discovered a sign-in form at /InmateLookup/login requiring email and password, plus direct links from the sheriff's site to the roster system. This reveals the entry point and authentication surface for the inmate lookup application.

## Facts
- GET https://jailroster.mctx.org/ returned HTTP 200, size 3341 bytes
- Login form found at action="/InmateLookup/login" with email and password POST fields
- Page title: "Sign In - Inmate Lookup System"
- GET https://www.mctxsheriff.org/divisions/jail_division/index.php returned HTTP 200, size 63926 bytes
- Links found to https://jailroster.mctx.org/ and https://jailroster.mctx.org/InmateLookup/login

## Concepts
- web endpoint discovery
- inmate lookup system
- auth form reconnaissance
- jailroster.mctx.org

## Files
- `/tmp/mctx_jail.html`
- `/tmp/mctx_div.html`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Extracted JS assets and TDCJ inmate search endpoints via terminal reconnaissance
description: Ran grep and curl to inspect vinehome.html and fetch TDCJ home page for offender/inmate search links
resource: agentmemory://observation/obs_mudtdup3_4a0b0af61885
tags: ["web reconnaissance", "endpoint discovery", "HTML link extraction", "grep regex", "commandrun"]
timestamp: 2026-09-23T08:01:35.653078+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A terminal command parsed vinehome.html for script tags and API/endpoint strings, then fetched the TDCJ homepage and extracted offender/inmate/search-related hrefs. The results reveal external JS dependencies and direct TDCJ inmate search URLs, useful for understanding the target application's frontend assets and locating inmate lookup endpoints.

## Facts
- vinehome.html references JS assets: beamer-embed.js, /browser.js, polyfills-RXSMFNKY.js, main-AOPPEV3X.js
- vinehome.html contains one API-adjacent CSS reference: apis.com/css?family=Roboto
- TDCJ home page (https://www.tdcj.texas.gov/index.html) fetched successfully: HTTP 200, 19678 bytes, saved to tdcj_home.html
- TDCJ inmate/search links discovered: /families/contact_inmates.html, /search.html, https://inmate.tdcj.texas.gov/InmateSearch/start.action, https://ivss.tdcj.texas.gov/search-training-event/

## Concepts
- web reconnaissance
- endpoint discovery
- HTML link extraction
- grep regex

## Files
- `vinehome.html`
- `tdcj_home.html`

_Importance: 5 · Confidence: 1_

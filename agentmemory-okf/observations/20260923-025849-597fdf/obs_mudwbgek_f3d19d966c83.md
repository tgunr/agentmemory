---
type: CommandRun
title: Extracted links from TDCJ start HTML page
description: Ran grep on tdcj_start.html to find navigation and inmate search URLs
resource: agentmemory://observation/obs_mudwbgek_f3d19d966c83
tags: ["HTML link extraction", "grep regex", "TDCJ inmate search", "commandrun"]
timestamp: 2026-09-23T09:23:42.666048+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

Extracted href links and inmate/offender search URL patterns from a saved TDCJ HTML page to identify navigation structure and inmate search endpoints. The results reveal the inmate search base URL at inmate.tdcj.texas.gov/InmateSearch/ and related offender information pages.

## Facts
- Command used grep -oiE to extract href attributes from /tmp/tdcj_start.html
- Found inmate search endpoint: https://inmate.tdcj.texas.gov/InmateSearch/
- Found search action path: InmateSearch/search.action
- Found offender info page: offender_info/email.html
- Found validation JS: offender_search_validation.js?ver=1
- Navigation links include Home, Intranet, Contact, Inmate Information, Find a Facility
- Exit code was 0 with no errors

## Concepts
- HTML link extraction
- grep regex
- TDCJ inmate search

## Files
- `/tmp/tdcj_start.html`

_Importance: 4 · Confidence: 1_

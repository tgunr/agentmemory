---
type: CommandRun
title: TDCJ offender search endpoint probe returns 404 on all URLs
description: Probed three Texas DCJ offender search URLs with curl
resource: agentmemory://observation/obs_mudtbrvi_806d0596e86c
tags: ["HTTP endpoint probing", "TDCJ offender search", "curl reconnaissance", "commandrun"]
timestamp: 2026-09-23T07:59:58.682647+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

Ran a curl reconnaissance loop against three TDCJ offender search endpoints to locate a working search form. All three URLs returned HTTP 404 with small error bodies, so no offender search page or input fields were discovered. The probe used a browser user agent and saved HTML to /tmp/t.html for potential inspection.

## Facts
- Probed https://offender.tdcj.texas.gov/OffenderSearch/start.jsp — HTTP 404, size 1012
- Probed https://inmate.tdcj.texas.gov/OffenderSearch/start.jsp — HTTP 404, size 1012
- Probed https://www.tdcj.texas.gov/offender_search/index.html — HTTP 404, size 5145
- No <form> or <input> HTML captured in output; grep results not shown
- Used custom Chrome user agent, 25s timeout per request, output saved to /tmp/t.html
- SSH known-hosts warning added for 192.168.88.7

## Concepts
- HTTP endpoint probing
- TDCJ offender search
- curl reconnaissance

## Files
- `/tmp/t.html`

_Importance: 4 · Confidence: 1_

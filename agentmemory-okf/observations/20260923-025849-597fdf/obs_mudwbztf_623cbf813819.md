---
type: CommandRun
title: TDCJ KS offender page returns HTTP 404
description: curl fetch of https://www.tdcj.texas.gov/ks_offender.html failed; no relevant links found
resource: agentmemory://observation/obs_mudwbztf_623cbf813819
tags: ["HTTP 404", "web scraping", "TDCJ offender lookup", "curl", "commandrun"]
timestamp: 2026-09-23T09:24:07.823011+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

Attempted to fetch the Texas Department of Criminal Justice KS offender page to locate historical/release/parole offender information, but the endpoint returned 404 and the response contained no matching links, suggesting the page may have moved or been removed.

## Facts
- curl to https://www.tdcj.texas.gov/ks_offender.html returned HTTP 404 with 5145 bytes downloaded
- Request used User-Agent: Mozilla/5.0 Chrome/126, 40s timeout, saved to /tmp/tdcj_ks.html
- grep for href links matching histor|releas|parole|offender returned no matches
- Command exit code was 0; working directory was /tmp

## Concepts
- HTTP 404
- web scraping
- TDCJ offender lookup
- curl

## Files
- `/tmp/tdcj_ks.html`

_Importance: 3 · Confidence: 1_

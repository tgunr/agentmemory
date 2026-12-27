---
type: CommandRun
title: DNS and HTTP probe of VINELink and TDCJ offender sites
description: Ran from /tmp; resolved hostnames and fetched https://www.vinelink.com/
resource: agentmemory://observation/obs_mudtdmw2_c196d66ad71e
tags: ["DNS resolution", "HTTP GET", "VINELink offender notification system", "commandrun"]
timestamp: 2026-09-23T08:01:25.535855+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

Resolved DNS for VINELink domains and the Texas TDCJ offender site, then fetched the VINELink homepage successfully (HTTP 200, 61743 bytes). The page title confirms VINELink; no vine-related API endpoint strings were extracted from the HTML.

## Facts
- www.vinelink.com resolves to 160.1.96.58 and 56.136.237.119
- vinelink.com resolves to the same IPs: 160.1.96.58 and 56.136.237.119
- offender.tdcj.texas.gov resolves to 168.58.228.5
- GET https://www.vinelink.com/ returned HTTP 200 with 61743 bytes, saved to /tmp/vinehome.html
- Page title is "VINELink"; no api[...]vine[...] URL patterns found in HTML

## Concepts
- DNS resolution
- HTTP GET
- VINELink offender notification system

## Files
- `/tmp/vinehome.html`

_Importance: 3 · Confidence: 1_

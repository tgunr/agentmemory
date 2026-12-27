---
type: CommandRun
title: TDCJ KS offender page download returns 404
description: curl fetch of Texas offender page flagged for plain HTTP
resource: agentmemory://observation/obs_mudwbuv3_53b11eb6a8d0
tags: ["HTTP security", "curl web scraping", "plain HTTP vulnerability", "Texas Department of Criminal Justice", "commandrun"]
timestamp: 2026-09-23T09:24:01.405238+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A curl command attempted to download the Texas Department of Criminal Justice KS offender page but received a 404 response with 5145 bytes. The command was flagged by a security scan for using unencrypted HTTP but was auto-approved. The subsequent grep searched the downloaded HTML for links related to historical releases or parole records.

## Facts
- Command ran in /tmp with user agent Mozilla/5.0 Chrome/126
- URL http://www.tdcj.texas.gov/ks_offender.html returned HTTP 404 with 5145 bytes downloaded
- HTML saved to /tmp/tdcj_ks.html
- grep searched for links matching histor, release, previous, parole, or record
- Security scan flagged HIGH: plain HTTP URL in execution context
- Command was auto-approved by smart approval despite security flag

## Concepts
- HTTP security
- curl web scraping
- plain HTTP vulnerability
- Texas Department of Criminal Justice

## Files
- `/tmp/tdcj_ks.html`

_Importance: 4 · Confidence: 1_

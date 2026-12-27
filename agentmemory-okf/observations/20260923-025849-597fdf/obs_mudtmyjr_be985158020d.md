---
type: CommandRun
title: curl reconnaissance of odyssey.mctx.org County Search page
description: Fetched Search.aspx?ID=100 with custom UA, saved cookies and HTML
resource: agentmemory://observation/obs_mudtmyjr_be985158020d
tags: ["web scraping", "ASP.NET", "curl HTTP reconnaissance", "form field extraction", "commandrun"]
timestamp: 2026-09-23T08:08:40.548611+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

Ran curl against the Odyssey county search endpoint to probe the ASP.NET page. The request succeeded with HTTP 200 and returned 6961 bytes. Session cookies were persisted to ody_c2.txt and the response body to ody_s100.html for subsequent parsing. Only one input/form name (MainContent) was extracted, and no title tag was found.

## Facts
- URL: https://odyssey.mctx.org/County/Search.aspx?ID=100
- HTTP response: 200 OK, 6961 bytes downloaded
- User-Agent: Mozilla/5.0 Chrome/126
- Cookies saved to /tmp/ody_c2.txt; HTML saved to /tmp/ody_s100.html
- No <title> tag content matched
- Unique form/input name attribute found: MainContent

## Concepts
- web scraping
- ASP.NET
- curl HTTP reconnaissance
- form field extraction

## Files
- `/tmp/ody_s100.html`
- `/tmp/ody_c2.txt`

_Importance: 4 · Confidence: 1_

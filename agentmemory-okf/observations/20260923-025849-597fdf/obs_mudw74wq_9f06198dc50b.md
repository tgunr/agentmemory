---
type: CommandRun
title: Texas Courts research site blocks curl with 403 Forbidden
description: curl request to research.txcourts.gov returned HTTP 403
resource: agentmemory://observation/obs_mudw74wq_9f06198dc50b
tags: ["HTTP 403 Forbidden", "web scraping", "user-agent blocking", "commandrun"]
timestamp: 2026-09-23T09:20:21.143994+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A curl request to https://research.txcourts.gov/ was made with a Chrome user agent to fetch the Texas Courts research page. The server responded with HTTP 403 Forbidden and only 520 bytes of content, indicating the site blocks automated or non-browser requests. The saved file rstx.html contains the standard 403 error page title.

## Facts
- HTTP status code: 403 Forbidden
- Response size: 520 bytes saved to /tmp/rstx.html
- HTML title tag: "403 Forbidden"
- User-Agent used: Mozilla/5.0 Chrome/126
- Command exit code: 0

## Concepts
- HTTP 403 Forbidden
- web scraping
- user-agent blocking

## Files
- `/tmp/rstx.html`

_Importance: 4 · Confidence: 1_

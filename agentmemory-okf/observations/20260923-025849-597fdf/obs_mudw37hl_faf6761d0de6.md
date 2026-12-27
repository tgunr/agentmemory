---
type: CommandRun
title: Tyler portal dashboard request blocked by AWS WAF human verification
description: curl GET to portal-txpotter.tylertech.cloud dashboard returned HTTP 405 with challenge page
resource: agentmemory://observation/obs_mudw37hl_faf6761d0de6
tags: ["AWS WAF", "bot protection", "Human Verification", "web scraping", "Tyler portal", "commandrun"]
timestamp: 2026-09-23T09:17:17.862053+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Attempted to access the Tyler Tech portal dashboard via curl with browser-like headers and cookie persistence. The request was intercepted by AWS WAF, returning a Human Verification challenge page instead of the dashboard, indicating bot protection is active on the portal. A Python parser was used to inspect the challenge HTML for embedded URLs and props.

## Facts
- Command used curl with Chrome UA, cookies from /tmp/pp_c.txt, and referer header to fetch https://portal-txpotter.tylertech.cloud/Portal/Home/Dashboard/29
- Response was HTTP 405 Method Not Allowed, 2344 bytes
- Body is an HTML "Human Verification" page (AWS WAF bot control challenge)
- Challenge page includes window.awsWafCookieDomainList = ['tylertech.cloud'] and window.gokuProps with a key
- Python snippet then parsed /tmp/pp_d29b.html to print first 600 chars and extract URL strings

## Concepts
- AWS WAF
- bot protection
- Human Verification
- web scraping
- Tyler portal

## Files
- `/tmp/pp_d29b.html`
- `/tmp/pp_c.txt`

_Importance: 5 · Confidence: 1_

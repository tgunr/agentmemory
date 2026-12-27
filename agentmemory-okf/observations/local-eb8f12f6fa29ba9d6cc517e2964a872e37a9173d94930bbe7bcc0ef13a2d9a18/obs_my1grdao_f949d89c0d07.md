---
type: CommandRun
title: Amazon order-history cookie request returned HTTP 200
description: Authenticated curl fetch succeeded; final grep found no signin matches and exited 1.
resource: agentmemory://observation/obs_my1grdao_f949d89c0d07
tags: ["Amazon order history", "cookie authentication", "curl HTTP request", "grep exit codes", "heredoc Python", "commandrun"]
timestamp: 2026-12-24T11:13:46.512989+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A terminal command used saved Amazon cookies to fetch the Amazon order-history page. The request itself succeeded with HTTP 200, but the overall command exited 1 because the final grep for signin found zero matches.

## Facts
- Built a Cookie header from /tmp/amazon_cookies.json and wrote it to /tmp/amz_cookie_header.txt; the header length was 2104 characters.
- curl requested https://www.amazon.com/gp/css/order-history?ref_=nav_orders_first with a Chrome/159 macOS user agent and returned HTTP 200 with the same effective URL.
- The response HTML was saved to /tmp/amz_home.html; the title grep produced no output.
- grep -c signin returned 0, causing exit code 1; tool metadata identifies this as no matches found, not an error.

## Concepts
- Amazon order history
- cookie authentication
- curl HTTP request
- grep exit codes
- heredoc Python

## Files
- `/tmp/amazon_cookies.json`
- `/tmp/amz_cookie_header.txt`
- `/tmp/amz_home.html`

_Importance: 5 · Confidence: 1_

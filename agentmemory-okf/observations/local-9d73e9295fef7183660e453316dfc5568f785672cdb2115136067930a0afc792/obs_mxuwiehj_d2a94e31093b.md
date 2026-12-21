---
type: file_write
title: Write Playwright diagnostic script for Amazon login flow
description: Creates /tmp/amz-login-diag3.py to poll and snapshot Amazon account homepage HTML
resource: agentmemory://observation/obs_mxuwiehj_d2a94e31093b
tags: ["Playwright", "persistent browser context", "login troubleshooting", "Amazon auth flow", "HTML snapshot polling", "file_write"]
timestamp: 2026-12-19T21:00:18.775598+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

A diagnostic script was created to monitor the Amazon account homepage during a manual login session using a persistent Chromium profile. It periodically snapshots the live page HTML to /tmp/amz-live.html for 7.5 minutes and logs URL path and HTML size, enabling observation of how the login redirects and page content change over time.

## Facts
- File written: /tmp/amz-login-diag3.py (799 bytes), lint status ok
- Uses Playwright sync API with chromium.launch_persistent_context and a temp profile dir prefixed "amz-diag3-"
- Launches headless=False (visible browser) to allow manual login
- Navigates to https://www.amazon.com/gp/css/homepage.html
- Loops for 450 seconds, pausing 10 seconds between iterations
- Each iteration writes page.content() to /tmp/amz-live.html and prints timestamp, URL path (query stripped), and HTML length
- Catches and prints per-iteration "page error" exceptions so the polling loop keeps running

## Concepts
- Playwright
- persistent browser context
- login troubleshooting
- Amazon auth flow
- HTML snapshot polling

## Files
- `/tmp/amz-login-diag3.py`
- `/tmp/amz-live.html`

_Importance: 4 · Confidence: 1_

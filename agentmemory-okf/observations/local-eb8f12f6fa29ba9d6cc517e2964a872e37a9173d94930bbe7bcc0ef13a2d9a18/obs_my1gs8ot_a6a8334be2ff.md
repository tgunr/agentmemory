---
type: file_write
title: Write Playwright probe script for Amazon order history
description: Created /tmp/amazon_probe2.py to test browser session with saved Amazon cookies
resource: agentmemory://observation/obs_my1gs8ot_a6a8334be2ff
tags: ["Playwright", "browser automation", "cookie injection", "headless Chromium", "Amazon order history", "file_write"]
timestamp: 2026-12-24T11:14:27.197204+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The agent created a reusable Playwright script to probe whether an authenticated Amazon session can reach the order history page using cookies from a local JSON file. The script detects sign-in or verification challenges and dumps page content for inspection. This supports debugging session validity and browser automation against Amazon.

## Facts
- Wrote /tmp/amazon_probe2.py (1504 bytes), verified and lint status ok.
- Python script uses Playwright sync API with Chromium and loads cookies from /tmp/amazon_cookies.json, converting them via a pw_cookie() helper (name, value, domain, path, httpOnly, secure, optional expires and sameSite).
- Takes user agent and headed/headless flag from sys.argv; navigates to https://www.amazon.com/gp/css/order-history?ref_=nav_orders_first with 60s domcontentloaded timeout and en-US locale.
- Polls page every 2 seconds up to 15 times, printing URL and title, and stops early if the title contains neither "Sign-In" nor "Verifying".
- Prints first 2000 characters of page body text and saves full page HTML to /tmp/amazon_probe2.html.

## Concepts
- Playwright
- browser automation
- cookie injection
- headless Chromium
- Amazon order history

## Files
- `/tmp/amazon_probe2.py`
- `/tmp/amazon_cookies.json`
- `/tmp/amazon_probe2.html`

_Importance: 3 · Confidence: 1_

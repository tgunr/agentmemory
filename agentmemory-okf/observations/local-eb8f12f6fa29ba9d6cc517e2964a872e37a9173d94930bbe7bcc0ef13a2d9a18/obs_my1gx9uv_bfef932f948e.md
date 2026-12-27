---
type: CommandRun
title: Amazon order history scraping failed with LayoutChangedError
description: Playwright script navigated to Amazon orders but found no recognisable order cards
resource: agentmemory://observation/obs_my1gx9uv_bfef932f948e
tags: ["web scraping", "Playwright browser automation", "Amazon order parsing", "LayoutChangedError", "commandrun"]
timestamp: 2026-12-24T11:18:21.991363+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A Python script using Playwright and the amazon-access library attempted to parse Amazon order history after loading saved cookies. The page loaded successfully, but parse_order_history raised LayoutChangedError because no recognisable order cards were found, indicating Amazon's orders page layout has changed and the parser needs updating.

## Facts
- Command ran for 7499ms and exited with code 1 (is_error: true)
- Error: amazon_access.errors.LayoutChangedError at orders.py line 424: orders page contained no recognisable order cards; layout may have changed
- Script loaded cookies from /tmp/amazon_cookies.json and used headless Chromium via Playwright sync API
- Target URL was https://www.amazon.com/your-orders/search/?opt=ab&search=computer with a custom UA containing "Agent/hermes"
- Command was auto-approved by a previously saved 'always' approval for script execution via heredoc

## Concepts
- web scraping
- Playwright browser automation
- Amazon order parsing
- LayoutChangedError

## Files
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src/amazon_access/orders.py`
- `/tmp/amazon_cookies.json`

_Importance: 5 · Confidence: 1_

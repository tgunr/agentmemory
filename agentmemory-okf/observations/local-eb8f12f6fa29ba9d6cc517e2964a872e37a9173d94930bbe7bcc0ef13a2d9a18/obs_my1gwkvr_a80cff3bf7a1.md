---
type: CommandRun
title: Playwright script fetched Amazon orders page HTML
description: Headless Chromium navigation with saved cookies to amazon.com/your-orders/orders
resource: agentmemory://observation/obs_my1gwkvr_a80cff3bf7a1
tags: ["Playwright browser automation", "Amazon orders scraping", "cookie-based authentication", "commandrun"]
timestamp: 2026-12-24T11:17:49.623100+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A headless Playwright script authenticated to Amazon using saved cookies, loaded the orders page, and dumped the HTML to /tmp/amz_orders_p0.html for parsing. The page contains search form references but no year filter links were extracted. This is part of an order-history extraction pipeline in the amazon-access project.

## Facts
- Script launched headless Chromium via Playwright sync API with user agent containing "Agent/hermes" and locale en-US
- Cookies loaded from /tmp/amazon_cookies.json and added to browser context before navigation
- Navigated to https://www.amazon.com/your-orders/orders, waited 2500ms, saved raw HTML to /tmp/amz_orders_p0.html
- No YEARLINK matches were printed; SEARCH pattern found at HTML offsets 267038 and 267479
- Final page URL confirmed as https://www.amazon.com/your-orders/orders; exit code 0, no error
- Python sys.path included /Users/davec/.hermes/amazon-access-src/amazon-access/src

## Concepts
- Playwright browser automation
- Amazon orders scraping
- cookie-based authentication

## Files
- `/tmp/amazon_cookies.json`
- `/tmp/amz_orders_p0.html`
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src`

_Importance: 5 · Confidence: 1_

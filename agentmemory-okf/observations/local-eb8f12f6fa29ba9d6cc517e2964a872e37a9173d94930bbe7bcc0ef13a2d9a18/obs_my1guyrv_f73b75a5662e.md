---
type: file_write
title: Amazon order history scraper written to /tmp/amazon_pages.py
description: Playwright-based script to parse Amazon order pages with session cookies
resource: agentmemory://observation/obs_my1guyrv_f73b75a5662e
tags: ["Playwright browser automation", "Amazon order scraping", "session cookie authentication", "HTML pagination parsing", "file_write"]
timestamp: 2026-12-24T11:16:34.315608+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

A Python scraping script was written to /tmp/amazon_pages.py that automates a headless Chromium browser via Playwright, injects Amazon session cookies, navigates to provided order history URLs, and parses orders using amazon_access.orders.parse_order_history. The script outputs parsed order details plus pagination link information for each URL, supporting iterative order history extraction.

## Facts
- File /tmp/amazon_pages.py written (1908 bytes), verified ok
- Uses sync_playwright Chromium headless browser with custom user agent and en-US locale
- Loads Amazon cookies from /tmp/amazon_cookies.json and adds them to browser context
- Imports parse_order_history from amazon_access.orders (path inserted: /Users/davec/.hermes/amazon-access-src/amazon-access/src)
- Accepts target URLs as sys.argv command-line arguments
- Prints order ID, date, total, item titles, next URL, has_more flag, and pagination link details per page
- Tool call ID: call_e6b7d6ca067f491b4426065d; task ID: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18

## Concepts
- Playwright browser automation
- Amazon order scraping
- session cookie authentication
- HTML pagination parsing

## Files
- `/tmp/amazon_pages.py`

_Importance: 4 · Confidence: 1_

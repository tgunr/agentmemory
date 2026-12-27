---
type: file_write
title: Created Playwright Amazon order-history probe script
description: Script loads saved Amazon cookies, opens order history, detects browser verification, and saves page artifacts.
resource: agentmemory://observation/obs_my1gq42f_1f8c9b9a035d
tags: ["Playwright Python", "Chromium automation", "cookie injection", "browser verification detection", "Amazon order history", "file_write"]
timestamp: 2026-12-24T11:12:47.895062+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

The agent created a reusable Playwright probe to inspect Amazon's order-history page using stored browser cookies. It is designed to detect browser-verification pages and capture the resulting page content and screenshot for debugging.

## Facts
- Wrote /tmp/amazon_probe.py, 1803 bytes, with lint status ok.
- Uses Playwright sync_api and Chromium, reads cookies from /tmp/amazon_cookies.json, and adds them to a new browser context.
- Accepts optional URL and headed mode arguments; defaults to the Amazon order-history page and headless mode unless headed is requested.
- Navigates with domcontentloaded and 60000 ms timeout, then polls for up to 10 two-second intervals while checking for verification text.
- Prints page URL, title, and up to 3000 characters of body text, saves /tmp/amazon_probe.html and /tmp/amazon_probe.png, and reports current cookie count.

## Concepts
- Playwright Python
- Chromium automation
- cookie injection
- browser verification detection
- Amazon order history

## Files
- `/tmp/amazon_probe.py`

_Importance: 5 · Confidence: 1_

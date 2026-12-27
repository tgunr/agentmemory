---
type: CommandRun
title: Amazon cookies extracted; orders page check failed with layout-changed
description: Terminal command ran Chrome cookie extraction and a headless amazon-orders list query
resource: agentmemory://observation/obs_my1hl5bn_20daaeabe201
tags: ["Amazon e-commerce automation", "Chrome cookie extraction", "headless browser CLI automation", "layout-changed error handling", "screenshot and HTML debugging", "commandrun"]
timestamp: 2026-12-24T11:36:55.859928+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

Cookie extraction from Chrome succeeded and wrote 14 cookies to /tmp/amazon_cookies.json. The subsequent headless amazon-orders query did not recognize an orders page and returned a layout-changed error, with screenshots and an HTML dump captured for debugging. This indicates the Amazon page or selector flow changed or the target page was not the expected orders list.

## Facts
- The Python script /tmp/amazon_extract_chrome_cookies.py extracted 14 cookies to /tmp/amazon_cookies.json; cookie values were not included in the summary.
- The cookies were associated with .amazon.com and www.amazon.com domains, including session/auth-related entries.
- Running ~/.venvs/amazon-access/bin/amazon-orders list --limit 1 --json --headless returned error code layout-changed with message not an orders page: no order cards or orders container.
- Failure artifacts were saved to /Users/davec/.hermes/amazon-access/screenshots/20261224-053652/order-history-1798112214470.png and /Users/davec/.hermes/amazon-access/screenshots/20261224-053652/order-history-1798112214470.html.
- The tool reported status ok and exit_code 0 despite the application-level layout-changed error.

## Concepts
- Amazon e-commerce automation
- Chrome cookie extraction
- headless browser CLI automation
- layout-changed error handling
- screenshot and HTML debugging

## Files
- `/tmp/amazon_extract_chrome_cookies.py`
- `/tmp/amazon_cookies.json`
- `/Users/davec/.hermes/amazon-access/screenshots/20261224-053652/order-history-1798112214470.png`
- `/Users/davec/.hermes/amazon-access/screenshots/20261224-053652/order-history-1798112214470.html`

_Importance: 5 · Confidence: 1_

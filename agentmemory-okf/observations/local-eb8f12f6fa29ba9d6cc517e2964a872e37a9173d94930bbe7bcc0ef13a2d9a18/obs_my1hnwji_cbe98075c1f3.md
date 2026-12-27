---
type: discovery
title: amazon-orders list failed with layout-changed error
description: Terminal check of Amazon order history and macOS Keychain session cookies
resource: agentmemory://observation/obs_my1hnwji_cbe98075c1f3
tags: ["amazon-orders CLI", "Amazon order history automation", "layout-changed detection", "headless browser scraping", "macOS Keychain session cookies", "discovery"]
timestamp: 2026-12-24T11:39:04.446337+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 7
confidence: 1
---
# Summary

Running the amazon-orders CLI in headless JSON mode for a single order hit Amazon's layout-changed guard, meaning the page it reached had no order cards or orders container. The CLI dumped a screenshot and HTML capture for inspection, and the session cookie credential exists in the Keychain. This indicates the scraper needs its selectors or flow updated rather than an auth problem.

## Facts
- The command ~/.venvs/amazon-access/bin/amazon-orders list --limit 1 --json --headless exited 0 but returned error code "layout-changed" with message "not an orders page: no order cards or orders container"
- Screenshot saved to /Users/davec/.hermes/amazon-access/screenshots/20261224-053900/order-history-1798112342650.png
- HTML dump saved to /Users/davec/.hermes/amazon-access/screenshots/20261224-053900/order-history-1798112342650.html
- macOS Keychain entry hermes-amazon / session.cookies is PRESENT, so stored cookie authentication is available
- Tool-level result was ok with exit_code 0; error_message was null, so the failure is inside the CLI's own JSON error payload

## Concepts
- amazon-orders CLI
- Amazon order history automation
- layout-changed detection
- headless browser scraping
- macOS Keychain session cookies

## Files
- `/Users/davec/.hermes/amazon-access/screenshots/20261224-053900/order-history-1798112342650.png`
- `/Users/davec/.hermes/amazon-access/screenshots/20261224-053900/order-history-1798112342650.html`

_Importance: 7 · Confidence: 1_

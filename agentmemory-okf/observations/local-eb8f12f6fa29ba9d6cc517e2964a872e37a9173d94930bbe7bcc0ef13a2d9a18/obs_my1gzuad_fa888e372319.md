---
type: CommandRun
title: Harvest Amazon order history to JSONL via Playwright
description: Python script using keychain-backed Chrome session cookies
resource: agentmemory://observation/obs_my1gzuad_fa888e372319
tags: ["web scraping", "Playwright automation", "Amazon order history", "JSONL export", "macOS Keychain session cookies", "commandrun"]
timestamp: 2026-12-24T11:20:21.781204+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A Python scraping script was executed to harvest the user's Amazon order history across multiple years into JSONL format. It reuses an existing signed-in Chrome session via macOS Keychain cookies, performs read-only GETs on order-history pages, and handles pagination, sign-out, and bot-check detection. Results are appended incrementally with resume capability, and the run completed without errors.

## Facts
- Script iterates Amazon order-history pages for years 2026 down to 2012, paginating until zero orders are returned
- Uses Playwright headless Chromium with user-agent and cookies loaded from macOS Keychain via KeychainSecretStore / MacKeychainBackend
- Secret names read: SESSION_COOKIES and SESSION_META; user-agent extracted from session meta
- Read-only GET requests only; detects sign-out (exit code 3) and bot-check pages (exit code 4)
- Output written incrementally to /tmp/amazon_orders_all.jsonl with resume support via done_keys set; progress logged to /tmp/amazon_orders_progress.txt
- Parses HTML using amazon_access.orders.parse_order_history; records include key, year, page, url, and orders array
- Tool call completed successfully in 1553 ms (status ok, no error)
- Amazon-access source imported from /Users/davec/.hermes/amazon-access-src/amazon-access/src

## Concepts
- web scraping
- Playwright automation
- Amazon order history
- JSONL export
- macOS Keychain session cookies

## Files
- `/tmp/amazon_orders_all.jsonl`
- `/tmp/amazon_orders_progress.txt`
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src`

_Importance: 5 · Confidence: 1_

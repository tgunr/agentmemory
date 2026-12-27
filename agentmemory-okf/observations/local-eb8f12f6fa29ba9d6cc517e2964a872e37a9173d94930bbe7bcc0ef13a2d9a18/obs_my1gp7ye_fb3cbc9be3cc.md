---
type: Error
title: amazon-orders list failed: layout-changed, no orders page detected
description: Terminal command to list 5 orders returned an Amazon layout-change error with screenshot and HTML dump
resource: agentmemory://observation/obs_my1gp7ye_fb3cbc9be3cc
tags: ["amazon-orders CLI", "layout-changed error", "orders page scraping", "screenshot and HTML dump debugging", "error"]
timestamp: 2026-12-24T11:12:06.278381+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

The agent ran the amazon-orders CLI to fetch up to 5 orders, but the tool detected the page no longer has order cards or an orders container, so it returned a layout-changed error instead of data. Screenshot and HTML dump were saved for debugging, indicating the Amazon page structure likely changed and the scraper/selector needs updating.

## Facts
- Command executed: ~/.venvs/amazon-access/bin/amazon-orders list --limit 5 --json (timeout 300s, duration 4703ms)
- amazon-orders returned error code layout-changed with message "not an orders page: no order cards or orders container"
- Command exited with code 7, though the shell wrapper reported exit_code 0 because of the trailing echo
- Debug artifacts written to /Users/davec/.hermes/amazon-access/screenshots/20261224-051201/order-history-1798110723797.png and .../order-history-1798110723797.html

## Concepts
- amazon-orders CLI
- layout-changed error
- orders page scraping
- screenshot and HTML dump debugging

## Files
- `/Users/davec/.hermes/amazon-access/screenshots/20261224-051201/order-history-1798110723797.png`
- `/Users/davec/.hermes/amazon-access/screenshots/20261224-051201/order-history-1798110723797.html`

_Importance: 5 · Confidence: 1_

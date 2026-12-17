---
type: Error
title: Browser execution failed: ModuleNotFoundError
description: Attempted to scrape eBay for RTX 3090 listings
resource: agentmemory://observation/obs_mvwgzxfj_f23504171a2e
tags: ["web scraping", "ModuleNotFoundError", "browser automation", "error"]
timestamp: 2026-10-31T14:02:10.298878+00:00
source: agentmemory
session_id: local-1bd42e92b2ba3c5acec47be25992c3991b859afb3302d7c4c136f74c99533faa
importance: 4
confidence: 1
---
# Summary

An attempt to automate eBay searching for GPU listings failed because the required 'browser_helpers' module was not found in the execution environment. This prevents the web scraping logic from running.

## Facts
- The script attempted to import 'browser_helpers' but failed.
- Error: ModuleNotFoundError: No module named 'browser_helpers'
- The script intended to use 'new_tab', 'goto_url', 'wait_for_load', 'js', and 'page_info' functions.

## Concepts
- web scraping
- ModuleNotFoundError
- browser automation

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_shot.py`

_Importance: 4 · Confidence: 1_

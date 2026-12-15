---
type: Error
title: Browser execution failed for Craigslist scraper
description: JavaScript ReferenceError during GPU hardware search
resource: agentmemory://observation/obs_mvze42gx_c91304aafe82
tags: ["web scraping", "JavaScript injection", "browser automation", "ReferenceError", "error"]
timestamp: 2026-11-02T15:04:43.130722+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 4
confidence: 1
---
# Summary

An attempt to scrape GPU prices from Craigslist via a browser automation script failed for all search terms. The script crashed because the JavaScript code tried to reference a variable 'q' that was not defined in the browser's execution environment.

## Facts
- Targeting Chicago Craigslist for RTX 3090, 4080, Tesla P40, and RTX A4000
- Error: ReferenceError: q is not defined in the injected JavaScript
- The error occurs because the Python variable 'q' was not correctly scoped or injected into the JavaScript execution context within the `js()` call

## Concepts
- web scraping
- JavaScript injection
- browser automation
- ReferenceError

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae`

_Importance: 4 · Confidence: 1_

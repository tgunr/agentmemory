---
type: CommandRun
title: Craigslist hardware search via browser_exec
description: Automated scraping attempt for GPU listings
resource: agentmemory://observation/obs_mw53syil_bc487b677977
tags: ["web scraping", "DOM parsing", "browser automation", "CSS selectors", "commandrun"]
timestamp: 2026-11-06T15:02:45.688590+00:00
source: agentmemory
session_id: local-01dd2c117cef4aaba2f69a0740069411065a1101c87559b9e8f6f9ca21bdb153
importance: 3
confidence: 1
---
# Summary

A Python script used browser automation to scrape GPU listings from Craigslist. While the page counts indicated that items were found, the specific CSS selectors/logic used for extraction failed to capture the title, price, and link data.

## Facts
- Searched Chicago Craigslist for "Tesla P40" and "RTX A4000".
- The Tesla P40 search found 7 items, but the scraper returned 0 results.
- The RTX A4000 search found 21 items, but the scraper returned 0 results.
- The JavaScript extraction logic failed to parse the listing details despite items being present in the DOM.

## Concepts
- web scraping
- DOM parsing
- browser automation
- CSS selectors

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_54238f4b068549af95a79be5ecdb0`

_Importance: 3 · Confidence: 1_

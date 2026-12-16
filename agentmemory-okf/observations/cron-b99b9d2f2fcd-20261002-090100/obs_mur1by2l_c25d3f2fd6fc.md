---
type: CommandRun
title: eBay Scraping for RTX 4080 Super
description: Web scraping via browser_exec for GPU price comparison
resource: agentmemory://observation/obs_mur1by2l_c25d3f2fd6fc
tags: ["web scraping", "e-commerce data extraction", "JavaScript DOM manipulation", "price comparison", "commandrun"]
timestamp: 2026-10-02T14:05:03.931395+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261002_090100
importance: 3
confidence: 1
---
# Summary

The agent performed a targeted web scrape on eBay to find used RTX 4080 Super graphics cards. While the first search yielded several relevant listings, the second specific query failed, likely due to eBay's search parameter handling or error page redirection.

## Facts
- Searched for "rtx+4080+super" and "geforce+rtx+4080+super+used" on eBay with condition set to Used (3000).
- Found 6 listings for "rtx+4080+super" with prices ranging from $990.00 to $1,149.99.
- The second search query ("geforce+rtx+4080+super+used") resulted in an eBay Error Page.
- Extracted product titles, prices, and URLs using custom JavaScript execution.

## Concepts
- web scraping
- e-commerce data extraction
- JavaScript DOM manipulation
- price comparison

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_37c1d3cf7b9c469f8444920f5f2d6500`

_Importance: 3 · Confidence: 1_

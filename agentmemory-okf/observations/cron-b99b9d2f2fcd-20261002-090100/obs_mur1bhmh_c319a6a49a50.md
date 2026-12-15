---
type: CommandRun
title: eBay GPU Search Scrape
description: Automated search for RTX 3090 and 4080 Super on eBay
resource: agentmemory://observation/obs_mur1bhmh_c319a6a49a50
tags: ["web scraping", "DOM manipulation", "JavaScript injection", "eBay search", "commandrun"]
timestamp: 2026-10-02T14:04:42.615220+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261002_090100
importance: 3
confidence: 1
---
# Summary

The agent executed a browser script to scrape used GPU listings on eBay. While the 3090 search was successful and returned structured data, the 4080 Super search hit an error page, indicating a potential query issue or eBay bot detection.

## Facts
- RTX 3090 search returned 8 listings ranging from $82.00 (parts) to $570.00.
- RTX 4080 Super search failed with an eBay Error Page and returned no results.
- The script uses JavaScript injection to parse item titles, prices, and URLs from eBay's listing structure.

## Concepts
- web scraping
- DOM manipulation
- JavaScript injection
- eBay search

_Importance: 3 · Confidence: 1_

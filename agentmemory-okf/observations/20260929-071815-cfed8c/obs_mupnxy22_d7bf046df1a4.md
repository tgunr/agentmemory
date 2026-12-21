---
type: CommandRun
title: Scraped Roomfitters recliner product pages from shopmyexchange.com
description: execute_code fetched and parsed ShopMyExchange HTML for recliner product data
resource: agentmemory://observation/obs_mupnxy22_d7bf046df1a4
tags: ["web scraping", "regex HTML parsing", "Next.js flight data extraction", "product data extraction", "commandrun"]
timestamp: 2026-10-01T15:02:29.540408+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 5
confidence: 1
---
# Summary

A Python script was executed to scrape ShopMyExchange product pages for Roomfitters recliners. It loaded a cached JSONL of products, filtered for infinite-position and wingback recliners, fetched each page, parsed Next.js flight data from the HTML, and printed extracted product names, URLs, and attribute matches such as brand, color, style, and type.

## Facts
- Code read cached product list from /Users/davec/.hermes/cache/scratch/sme_easy_chairs.jsonl
- Deduplicated products by id, then filtered for id DSCO2033873931 or names containing "infinite" or ("wingback" and "recliner")
- Fetched each target URL with urllib using a Chrome User-Agent header and 40s timeout
- Extracted self.__next_f.push flight data chunks from HTML via regex and parsed JSON-escaped strings
- Scraped Roomfitters Mid-Century Modern Suede Recliner (DSCO2052305616)
- Scraped Roomfitters Dual Motor Power Lift Recliner variants (DSCO2026312658, DSCO2026456117, DSCO2026456153)
- Extracted attribute blocks including Brand, Color, Color Family, Size, Style, Type from product pages
- Code ran with a 120s timeout and completed successfully

## Concepts
- web scraping
- regex HTML parsing
- Next.js flight data extraction
- product data extraction

## Files
- `/Users/davec/.hermes/cache/scratch/sme_easy_chairs.jsonl`

_Importance: 5 · Confidence: 1_

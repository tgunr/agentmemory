---
type: CommandRun
title: Scraped IKEA product page for ARNÄSVALL armchair
description: Python urllib fetch of https://www.ikea.com/us/en/p/recliner-rocker-and-swivel-armchair-hakebo-gray-green-90614071/
resource: agentmemory://observation/obs_mumnqpsg_85c9f057e8f5
tags: ["web scraping", "IKEA product page", "regex price extraction", "CMP cookie consent blocking", "Python urllib", "commandrun"]
timestamp: 2026-09-29T12:33:33.709791+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 5
confidence: 1
---
# Summary

An inline Python script fetched an IKEA product page using urllib with a browser-like User-Agent. It extracted the product title ($499 price visible in JSON fields) but the page description was replaced by a CMP visibility message, suggesting IKEA serves consent-gated content that blocks automated scrapers from reading full product details.

## Facts
- Product title: ARNÄSVALL recliner rocker and swivel armchair, Hakebo gray-green - IKEA
- JSON price fields found: ['499', '499', '499'] indicating $499
- No prices matched the regex \$([\d,]+\.\d{2}) pattern
- Description regex returned 'CMP visibility message', indicating consent-management content blocking page body
- Fetch succeeded with status 200, execution took ~0.99s, exit code 0

## Concepts
- web scraping
- IKEA product page
- regex price extraction
- CMP cookie consent blocking
- Python urllib

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Scraped IKEA recliners category page via Python
description: Fetched https://www.ikea.com/us/en/cat/recliners-47359/ and extracted product names/prices with regex
resource: agentmemory://observation/obs_mumnq1vb_41427b7da017
tags: ["web scraping", "regex extraction", "IKEA product catalog", "commandrun"]
timestamp: 2026-09-29T12:33:02.707464+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 5
confidence: 1
---
# Summary

A Python script fetched the IKEA US recliners category page with a browser-like User-Agent and applied regex patterns to extract embedded product names and prices. The page loaded successfully but the expected JSON product data was not captured by the patterns, yielding only "SÖDERHAMN covers" and no prices or tiles. This indicates the page structure or embedded data format differs from the assumed regex.

## Facts
- HTTP status: 200; response body length: 914,426 bytes
- Regex match found one name: "SÖDERHAMN covers"
- No priceNumeral matches, no product tile matches, and no recliner name mentions found
- Execution duration: 0.83s; exit code 0

## Concepts
- web scraping
- regex extraction
- IKEA product catalog

## Files
- `https://www.ikea.com/us/en/cat/recliners-47359/`

_Importance: 5 · Confidence: 1_

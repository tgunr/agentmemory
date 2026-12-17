---
type: CommandRun
title: Scrape Craigslist Chicago for GPUs
description: Automated web scraping using browser_exec
resource: agentmemory://observation/obs_mwc93mow_ee843c30441d
tags: ["web scraping", "data extraction", "regex filtering", "browser automation", "commandrun"]
timestamp: 2026-11-11T15:05:24.892534+00:00
source: agentmemory
session_id: local-c03da76548ff82548076b4621862a4489cf9f596ec1c07e95fbe32c14183a0c7
importance: 4
confidence: 1
---
# Summary

The agent executed a custom JavaScript/Python script via a browser to scrape GPU listings from Craigslist. It successfully extracted titles, prices, and locations for several RTX models while filtering out non-relevant "wanted" ads.

## Facts
- Target site: chicago.craigslist.org
- Search queries: rtx 3090, rtx 4080, tesla p40, rtx a4000
- Extracted fields: title, price, location, href
- Noise filtering applied using regex to exclude 'wanted' or 'buying' posts

## Concepts
- web scraping
- data extraction
- regex filtering
- browser automation

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_b582ce2644a04cf598e01f09088b14ef`

_Importance: 4 · Confidence: 1_

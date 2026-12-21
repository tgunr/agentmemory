---
type: CommandRun
title: GPU price monitor script run — 2026-10-04 report
description: Ran gpu_price_monitor.sh in ollama profile; exit code 0
resource: agentmemory://observation/obs_mutw2lzm_eb4e5764f083
tags: ["GPU price monitoring", "web scraping", "scraper failures (n/a results)", "used GPU market pricing", "NVIDIA RTX 3090 / 4090 / 4080 Super", "Tesla P40 24GB", "bargain hunting", "commandrun"]
timestamp: 2026-10-04T14:01:08.815330+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261004_090009
importance: 4
confidence: 1
---
# Summary

The GPU price monitor script ran successfully and produced its morning report for 2026-10-04, aggregating prices across GPUDojo, SecondHandSilicon, TheComparator, Craigslist Chicago, and eBay search links. Only a subset of sources returned parseable data: 3090 and Tesla P40 prices from GPUDojo, and 3090/4080 Super averages from SecondHandSilicon; Craigslist and several other lookups came back n/a or no parseable listings, suggesting scraper breakage or empty results. The eBay section only emits search URLs intended for a browser tool rather than live prices.

## Facts
- Script path: /Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh (workdir /Users/davec/.hermes/profiles/ollama), timeout 300s, exit_code 0
- Report timestamp header: "GPU Price Monitor — 2026-10-04 09:00 CDT"
- GPUDojo rtx-3090: Used from $1,399 | New from $1,700
- GPUDojo tesla-p40: Used from $325 | New from $350
- GPUDojo rtx-4090 and rtx-a4000: n/a (both used and new)
- SecondHandSilicon nvidia-rtx-3090 averages $1257
- SecondHandSilicon nvidia-rtx-4080-super averages $1234
- SecondHandSilicon nvidia-geforce-rtx-4090: n/a
- TheComparator 3090: n/a
- Craigslist (chicago) live listings for rtx 3090, rtx 4080, tesla p40, rtx a4000 all returned "(no parseable listings)"
- eBay used-search links generated for rtx 3090 24gb, rtx 4080 super, tesla p40 24gb, rtx a4000 (sorted by price ascending, condition=used, LH_ItemCondition=3000)
- Sources listed: gpudojo.com, secondhandsilicon.com, thecomparator.tech, craigslist.org, ebay.com — verify before buying

## Concepts
- GPU price monitoring
- web scraping
- scraper failures (n/a results)
- used GPU market pricing
- NVIDIA RTX 3090 / 4090 / 4080 Super
- Tesla P40 24GB
- bargain hunting

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 4 · Confidence: 1_

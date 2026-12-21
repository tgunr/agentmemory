---
type: Observation
title: Craigslist Chicago GPU listing scrape
description: Browser automation extracted first 8 result rows for four GPU search queries.
resource: agentmemory://observation/obs_mur1a27j_14ff2a9023ce
tags: ["Craigslist scraping", "browser automation", "DOM extraction", "used GPU market", "JavaScript in browser", "observation"]
timestamp: 2026-10-02T14:03:35.980017+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261002_090100
importance: 5
confidence: 1
---
# Summary

The agent used browser_exec to scrape Craigslist Chicago listing rows for GPU search terms and extract titles, prices, and links. The RTX 4080 query produced several concrete GPU/PC price points, while the other queries were noisy with buy-server ads and placeholders. This data is useful for gauging used GPU availability and pricing but needs follow-up to filter out non-GPU and incomplete results.

## Facts
- browser_exec returned success true with exit_code 0 while running JavaScript against chicago.craigslist.org search/sss results sorted by date.
- Queries were rtx+3090, rtx+4080, tesla+p40, and rtx+a4000; each page was waited on for 3 seconds after navigation.
- The extractor selected div.cl-search-result rows, took the first 8, and returned trimmed title, price text from .price/.cl-search-price/[class*=price], and the first /d/ link href without query parameters.
- RTX 4080 results included Razer Blade 16 RTX 4080 laptop at $1,980, GeForce RTX 4080 at $700 in Niles, Nvidia RTX 4080 at $850 in McCordsville, and an RTX 4080 SUPER gaming PC with i9-14900KF/64GB DDR5/2TB NVMe at $2,150 in Walled Lake.
- Other RTX 4080 results included a Dell 34-inch QHD gaming monitor at $299, a Lenovo ThinkCentre desktop at $69, and a premium compact 4K gaming desktop at $1,299.
- RTX 3090, Tesla P40, and RTX A4000 top rows were dominated by buy-server ads such as WE BUY COMPUTER SERVERS FROM DELL, SUPERMICRO, HP, HPE, CISC and by placeholder ?/n/a entries; no clear target GPU sale was captured in the visible top 8.
- The printed output was truncated during the rtx+a4000 section, so full Tesla P40 and RTX A4000 result details are not available from this observation.

## Concepts
- Craigslist scraping
- browser automation
- DOM extraction
- used GPU market
- JavaScript in browser

_Importance: 5 · Confidence: 1_

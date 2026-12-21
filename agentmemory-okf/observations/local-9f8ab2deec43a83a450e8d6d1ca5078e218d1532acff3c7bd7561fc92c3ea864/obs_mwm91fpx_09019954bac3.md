---
type: Search
title: Craigslist Chicago search for Tesla P40 returns no relevant listings
description: Browser scrape of Craigslist search results sorted by date
resource: agentmemory://observation/obs_mwm91fpx_09019954bac3
tags: ["web scraping", "browser automation", "Craigslist search", "Tesla P40 GPU", "DOM querySelectorAll", "买卖信息检索", "search"]
timestamp: 2026-11-18T15:01:24.304631+00:00
source: agentmemory
session_id: local-9f8ab2deec43a83a450e8d6d1ca5078e218d1532acff3c7bd7561fc92c3ea864
importance: 3
confidence: 1
---
# Summary

A browser_exec script searched Craigslist Chicago for "tesla p40" sorted by date and scraped the anchor text. The scrape only returned site navigation links plus five duplicate "we buy computer servers" wanted ads, indicating zero matching Tesla P40 listings. The selector approach was too broad because it captured boilerplate rather than listing-specific elements.

## Facts
- Navigated to https://chicago.craigslist.org/search/sss?query=tesla+p40&sort=date
- Extracted innerText of all anchor tags, filtered to length > 5 and < 80, first 15 results
- Results contained only Craigslist navigation chrome (hidden, wanted, fair housing, safety tips, prohibited items, product recalls, avoiding scams, show hidden, refresh favorites/hidden lists)
- Remaining results were repeated identical listings: "WE BUY COMPUTER SERVERS FROM DELL, SUPERMICRO, HP, HPE, CISCO & MORE."
- No actual Tesla P40 GPU listings appeared; success=true, exit_code=0

## Concepts
- web scraping
- browser automation
- Craigslist search
- Tesla P40 GPU
- DOM querySelectorAll
- 买卖信息检索

_Importance: 3 · Confidence: 1_

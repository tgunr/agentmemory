---
type: CommandRun
title: Scraped shopmyexchange.com search page 1 for easy chairs
description: Parsed Next.js flight data; 36 products found, 5926 total reported
resource: agentmemory://observation/obs_mupnpklv_347e1262e73e
tags: ["web scraping", "Next.js flight data parsing", "self.__next_f.push", "JSONDecoder.raw_decode", "JSONL output", "pagination", "shopmyexchange.com", "commandrun"]
timestamp: 2026-10-01T14:55:58.863500+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 5
confidence: 1
---
# Summary

A scratch script successfully reverse-engineered shopmyexchange.com's Next.js flight-data format to scrape search results for "easy chair." It verified the pipeline on page 1, extracting 36 product records and confirming a reported total of 5926, then wrote a normalized JSONL file. This establishes a working scraper pattern that can be extended to paginate through the remaining results.

## Facts
- Script fetched https://www.shopmyexchange.com/browse?query=easy+chair&pageNo=1 with a desktop Chrome User-Agent header
- Parser extracts self.__next_f.push([1,"..."]) chunks, JSON-decodes them, then uses JSONDecoder.raw_decode on the "records":[ payload
- Page 1 returned 36 products; site reports total of 5926 matching items
- Output written as JSONL to /Users/davec/.hermes/cache/scratch/sme_easy_chairs.jsonl
- slim() schema fields: id, name, brand, url (prefixed https://www.shopmyexchange.com), price, msrp, stock, cat, sub
- price prefers variants[0].activePrice, falls back to listPrice; msrp from variants[0].msrp; stock from variants[0].stockStatus
- cat is parentCategories[0]; sub is productSubType
- Sample product: id DSCO2049335843, "Best Choice Products Set of 2 Zero Gravity Lounge Chair Recliners", price 143, msrp 185.99, stock true, cat "Outlet", sub "Furniture"
- Second sample: "Lifestyle Solutions Westin Rolled Arm Chair" at price 269
- Execution succeeded in 1.68s, exit_code 0, in a reused session kernel

## Concepts
- web scraping
- Next.js flight data parsing
- self.__next_f.push
- JSONDecoder.raw_decode
- JSONL output
- pagination
- shopmyexchange.com

## Files
- `/Users/davec/.hermes/cache/scratch/sme_easy_chairs.jsonl`

_Importance: 5 · Confidence: 1_

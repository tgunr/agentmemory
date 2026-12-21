---
type: CommandRun
title: Python script filters and lists recliner products from JSONL cache
description: execute_code tool ran inline Python against /Users/davec/.hermes/cache/scratch/sme_easy_chairs.jsonl
resource: agentmemory://observation/obs_mupnvrz4_ac36e5ea53f5
tags: ["Python data filtering", "JSONL processing", "regex keyword matching", "product catalog query", "commandrun"]
timestamp: 2026-10-01T15:00:48.350455+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

A Python script was executed to query a cached product JSONL file, deduplicating entries and filtering for living-room recliners and lounge chairs using keyword and exclusion regexes. Results were sorted by price and a slice (indices 60-129) was printed, showing mid-range recliner options from brands like Roomfitters, Homelegance, and Ashley. The total count was printed but truncated in the captured output.

## Facts
- Script reads sme_easy_chairs.jsonl, deduplicates products by id field
- Filters candidates using regex for recliner keywords: reclin, push.?back, rocker, wall.?hugg, hi.?leg, high.?leg
- Excludes office/outdoor/patio/gaming/massage/baby and other non-living-room categories via negative regex
- Sorts remaining products by price ascending and prints items index 60 through 129
- Output shows 70 product lines with price, brand (truncated to 20 chars), and name (truncated to 78 chars)
- Printed total count of living products but output was truncated before showing it
- Brands include Roomfitters, Homelegance, Flash Furniture, Ashley, Streamdale Furniture, La-Z-Boy, Best Home Furnishing, LEEHARD, Karat Home, Relax-A-Lounger, Hivvago, AGAILE
- Prices in displayed range span roughly $450.89 to $647.09+

## Concepts
- Python data filtering
- JSONL processing
- regex keyword matching
- product catalog query

## Files
- `/Users/davec/.hermes/cache/scratch/sme_easy_chairs.jsonl`

_Importance: 4 · Confidence: 1_

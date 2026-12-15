---
type: FileRead
title: Read Craigslist parser script
description: Inspecting gpu_cl_parse.py for GPU price monitoring
resource: agentmemory://observation/obs_mw28uz9z_a81f781d73f9
tags: ["regex parsing", "web scraping", "static HTML parsing", "data cleaning", "fileread"]
timestamp: 2026-11-04T15:00:59.540987+00:00
source: agentmemory
session_id: local-4acb777864c599ae190a1871293e586fa3649e0f8eed48f22c184a3788be4169
importance: 3
confidence: 1
---
# Summary

The user read the Python helper script used for scraping Craigslist listings. This script extracts titles, prices, locations, and URLs from raw HTML while filtering out commercial noise.

## Facts
- The script parses Craigslist's no-JS static HTML shell (cl-static-search-results).
- Uses regex patterns (LI_RE, A_RE, TITLE_RE, PRICE_RE, LOC_RE) to extract listing data.
- Includes a NOISE_RE filter to exclude non-product ads (e.g., "we buy", "wanted").
- Designed to be called by a shell script (gpu_price_monitor.sh) via stdin.

## Concepts
- regex parsing
- web scraping
- static HTML parsing
- data cleaning

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_cl_parse.py`

_Importance: 3 · Confidence: 1_

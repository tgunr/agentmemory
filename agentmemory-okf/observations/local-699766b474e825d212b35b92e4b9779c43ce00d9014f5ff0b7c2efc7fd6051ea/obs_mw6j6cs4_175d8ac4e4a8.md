---
type: FileRead
title: Read GPU Price Monitor Script
description: /Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh
resource: agentmemory://observation/obs_mw6j6cs4_175d8ac4e4a8
tags: ["bash web scraping", "exponential backoff", "html parsing", "rate limiting", "scraping fallback logic", "fileread"]
timestamp: 2026-11-07T15:00:51.121823+00:00
source: agentmemory
session_id: local-699766b474e825d212b35b92e4b9779c43ce00d9014f5ff0b7c2efc7fd6051ea
importance: 4
confidence: 1
---
# Summary

The user read the source code of a Bash script designed to scrape GPU market prices. The script demonstrates complex web scraping patterns including user-agent spoofing, error handling for rate limiting, and multi-source data extraction.

## Facts
- The script monitors GPU prices from GPUDojo, SecondHandSilicon, TheComparator, and Craigslist.
- It includes a robust retry mechanism (3x with backoff) that checks HTTP status codes and rate-limit phrases (e.g., "too many requests") instead of just grepping for "429".
- Craigslist parsing is delegated to an external Python script: gpu_cl_parse.py.
- It uses a Python snippet within the shell script to strip HTML tags and scripts from fetched content.
- Specific URL slug handling is required for different sites (e.g., SecondHandSilicon requires specific formats like "nvidia-rtx-4090").

## Concepts
- bash web scraping
- exponential backoff
- html parsing
- rate limiting
- scraping fallback logic

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 4 · Confidence: 1_

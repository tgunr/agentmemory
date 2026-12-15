---
type: CommandRun
title: Run GPU price monitor script
description: Executing gpu_price_monitor.sh to fetch market data
resource: agentmemory://observation/obs_mxnlzmtv_1eb9ff4dc0db
tags: ["market price monitoring", "web scraping", "GPU pricing", "commandrun"]
timestamp: 2026-12-14T18:31:23.731255+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 3
confidence: 1
---
# Summary

The user executed a bash script to scrape and aggregate current market prices for various GPUs across multiple vendors. The results provide a comparison of used and new prices, aiding in purchase decisions.

## Facts
- Script located at /Users/davec/.hermes/scripts/gpu_price_monitor.sh
- Output aggregated data from GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay
- Current prices for RTX 3090, 4090, 4080-super, Tesla P40, and A4000 are reported
- Craigslist live listings found for RTX 5080 (mislabeled?) and Razer Blade 16 (RTX 4080)

## Concepts
- market price monitoring
- web scraping
- GPU pricing

## Files
- `/Users/davec/.hermes/scripts/gpu_price_monitor.sh`
- `/tmp/gpu_monitor_out.md`
- `/tmp/gpu_monitor_err.txt`

_Importance: 3 · Confidence: 1_

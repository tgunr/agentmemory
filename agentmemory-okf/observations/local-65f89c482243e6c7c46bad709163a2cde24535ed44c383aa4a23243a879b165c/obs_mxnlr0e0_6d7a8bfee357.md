---
type: FileRead
title: Read GPU Price-Watch Workflow Reference
description: Documentation for automating GPU price monitoring and deal alerts
resource: agentmemory://observation/obs_mxnlr0e0_6d7a8bfee357
tags: ["web scraping", "cron job automation", "rate limiting", "browser automation", "price monitoring", "telegram bot integration", "fileread"]
timestamp: 2026-12-14T18:24:41.400710+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 4
confidence: 1
---
# Summary

The user read a reference document outlining a workflow for turning GPU recommendations into a daily price monitoring cron job. The document details specific scraping strategies, rate-limiting mitigations, and the necessity of using browser-based tools for certain websites.

## Facts
- Sources include gpudojo.com, secondhandsilicon.com, thecomparator.tech, eBay, and Craigslist.
- eBay and Craigslist require a browser tool due to HTTP 403 or JS-heavy rendering (Craigslist returns empty JS shell to curl).
- GPUDojo price patterns match regex: \$ ?[0-9,]+
- The script should implement fetch_retry with backoff and a 1-2s sleep between sources to avoid rate limiting.
- Telegram delivery requires a dedicated bot token per Hermes profile to avoid lock errors.

## Concepts
- web scraping
- cron job automation
- rate limiting
- browser automation
- price monitoring
- telegram bot integration

## Files
- `/Users/davec/.hermes/_retired/ollama-20261214_003800/skills/.archive/server-hardware-assessment/references/gpu-price-watch.md`

_Importance: 4 · Confidence: 1_

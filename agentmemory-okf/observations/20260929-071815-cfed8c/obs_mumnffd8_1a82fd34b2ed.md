---
type: Error
title: browser_exec failed: browser-use CLI not installed
description: Attempted Amazon product scraping via browser automation
resource: agentmemory://observation/obs_mumnffd8_1a82fd34b2ed
tags: ["browser automation", "web scraping", "CLI dependency", "error"]
timestamp: 2026-09-29T12:24:46.986407+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

A browser automation script attempted to open an OKUP Office Chair Amazon listing and scrape its title, price, and availability, but the browser-use CLI dependency is missing, causing the tool to return an installation error instead of executing.

## Facts
- Tool: browser_exec
- Target URL: https://www.amazon.com/OKUP-Office-Chair-Footrest-Comfortable/dp/B0F7QV33VN
- Error: The PM-managed browser-use CLI is not installed
- Installation instruction: Run `hermes tools` (Browser Automation → Browser Use)
- Script intent: extract product title, price, and availability via DOM selectors

## Concepts
- browser automation
- web scraping
- CLI dependency

## Files
- `none`

_Importance: 4 · Confidence: 1_

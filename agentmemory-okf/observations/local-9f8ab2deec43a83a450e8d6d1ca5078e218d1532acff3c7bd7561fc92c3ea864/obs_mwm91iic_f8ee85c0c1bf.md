---
type: Search
title: Craigslist Chicago search for RTX A4000 and RTX 4080 listings
description: Browser automation queried recent GPU listings on chicago.craigslist.org
resource: agentmemory://observation/obs_mwm91iic_f8ee85c0c1bf
tags: ["Craigslist listing search", "GPU price/inventory monitoring", "browser automation", "RTX A4000", "RTX 4080", "DOM text extraction", "search"]
timestamp: 2026-11-18T15:01:27.919856+00:00
source: agentmemory
session_id: local-9f8ab2deec43a83a450e8d6d1ca5078e218d1532acff3c7bd7561fc92c3ea864
importance: 3
confidence: 1
---
# Summary

A browser automation script navigated to Chicago Craigslist search pages for "rtx a4000" and "rtx 4080", sorted by date, and extracted listing link text via JavaScript. The only standalone GPU offering found was an NVIDIA RTX A4000 16GB listed as new/pristine with two available; the 4080 match was a Razer Blade 16 laptop. This indicates fairly sparse local inventory for these cards.

## Facts
- Searched chicago.craigslist.org for "rtx a4000" sorted by date (newest first)
- RTX A4000 results: "NVIDIA RTX A4000 16GB NEW PRISTINE (2 available)"
- Second A4000 hit was a full system listing: "High end computers: i9-10900K 32GB DDR4 RTX 3050 8GB ASUS Motherboard"
- Searched chicago.craigslist.org for "rtx 4080" sorted by date
- RTX 4080 result: "Razer Blade 16 w/ Nvidia RTX 4080 Gaming Laptop"
- Filter logic kept anchor innerText between 5 and 80 chars matching /a4000|rtx/i or /4080/i
- Script exited with code 0, success true

## Concepts
- Craigslist listing search
- GPU price/inventory monitoring
- browser automation
- RTX A4000
- RTX 4080
- DOM text extraction

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_2e34b0a2d7b34e1e9b8766ded457e599`

_Importance: 3 · Confidence: 1_

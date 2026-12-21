---
type: Observation
title: Scraped ShopMyExchange Roomfitters recliner product page
description: Python fetch and Next.js embedded-data extraction for a charcoal upholstered recliner
resource: agentmemory://observation/obs_mupnww8t_cdcd2d161b90
tags: ["web scraping", "Next.js flight data", "Python urllib", "e-commerce product metadata", "recliner furniture", "observation"]
timestamp: 2026-10-01T15:01:40.538039+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 3
confidence: 1
---
# Summary

Python code scraped a ShopMyExchange product page and parsed embedded Next.js flight data. The matched text exposed the product title, category/brand/color/material/shape/style metadata, and product-path identifiers, providing a starting point for later price, inventory, or specification extraction.

## Facts
- Fetched https://www.shopmyexchange.com/roomfitters-push-back-recliner-chair-comfortable-upholstered-recliner-for-living-room-and-lounge-spaces-charcoal/DSCO2019982571 with urllib.request using a Chrome User-Agent and a 40-second timeout, decoding UTF-8 while ignoring errors.
- Extracted 456,547 characters from self.__next_f.push chunks; a keyword regex found 18 long strings matching recliner, footrest, leg rest, upholstered, or push.
- Product title found: Roomfitters Push Back Recliner Chair, Comfortable Upholstered Recliner for Living Room and Lounge Spaces, Charcoal.
- Product metadata found: Type Recliners; Brand Roomfitters; Color Charcoal; Color Family Gray; Material Fabric; Shape Rectangular; Size No Size; Style Modern.
- Page data included product-path identifiers DSCO2019982571 and DSCO1305457036, with DSCO1305457036 appearing in URL forms including /scs/ and /ub/.

## Concepts
- web scraping
- Next.js flight data
- Python urllib
- e-commerce product metadata
- recliner furniture

_Importance: 3 · Confidence: 1_

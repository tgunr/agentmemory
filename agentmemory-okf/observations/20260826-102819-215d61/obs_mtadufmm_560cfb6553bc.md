---
type: Observation
title: Loaded product-price-monitor skill
description: Skill metadata and procedure for monitoring product, flight, or listing prices
resource: agentmemory://observation/obs_mtadufmm_560cfb6553bc
tags: ["product price monitoring", "availability alerts", "cronjob scheduling", "price normalization and currency conversion", "state file tracking", "duplicate alert suppression", "observation"]
timestamp: 2026-08-26T17:43:34.555636+00:00
source: agentmemory
session_id: 20260826_102819_215d61
importance: 5
confidence: 1
---
# Summary

The agent loaded the product-price-monitor skill to understand how to watch item prices or availability and alert on target conditions. The skill defines a one-time foreground setup followed by recurring cronjob ticks, with state-file tracking and duplicate suppression. It is relevant for implementing or invoking a price watch rather than answering a single price question.

## Facts
- Skill name is product-price-monitor, version 0.1.0, authored by Ben Barclay (benbarclay) for Hermes Agent, license MIT, supported on linux, macos, and windows.
- Skill watches a concrete purchasable item and alerts on a normalized all-in price or availability condition, explicitly handling variants, taxes, fees, currencies, stock, cancellation terms, and duplicate alerts.
- Setup is foreground and one-time: define exact item and alert condition, fetch a bounded live baseline with web_extract or browser_navigate, record retrieval time and price details, write the watch contract to ~/.hermes/price-watches/<watch-slug>.json, then create a cronjob scheduled every 6h that loads the skill and runs the tick with the user's delivery destination.
- Each tick re-fetches and normalizes the source, converts currency only with a timestamped rate while retaining source currency, separates base price, mandatory fees, shipping, taxes, total, and availability, and treats a failed fetch as unknown state without overwriting the last good observation with an error page.
- Alerts trigger on threshold entry, qualifying availability, material lower price, or recovery as requested; the state file stores the last good observation and last alert fingerprint to suppress duplicate offers and respect cooldown.
- Delivered alerts include exact item and variant, observed all-in price and source currency, availability and terms, threshold, retrieval timestamp, source link, and important uncertainty; they must never claim inventory is reserved, and the skill stays silent when nothing qualifies unless a periodic all-clear was requested.
- Do not use this skill for one-off current-price lookups; use web_search or web_extract directly for those.

## Concepts
- product price monitoring
- availability alerts
- cronjob scheduling
- price normalization and currency conversion
- state file tracking
- duplicate alert suppression

## Files
- `~/.hermes/price-watches/<watch-slug>.json`

_Importance: 5 · Confidence: 1_

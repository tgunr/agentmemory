---
type: WebFetch
title: Web Scraping Pricing and Product Configuration Logic
description: Analyzing Carlton Crafted design estimator behavior
resource: agentmemory://observation/obs_mxnvpvwn_20812a7a71e0
tags: ["web scraping", "pricing logic", "dynamic DOM manipulation", "e-commerce product configuration", "webfetch"]
timestamp: 2026-12-14T23:03:45.095812+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 5
confidence: 1
---
# Summary

The agent executed complex JavaScript via a browser to probe the site's estimator logic. It verified how changing processes, sizes (e.g., 24x96 vs 16x20), and finishes (solid vs multi-color) impacts the price ranges and cost breakdowns.

## Facts
- Tested 'Floral' category designs via browser automation.
- Identified three main processes: CNC, Laser, and Solid/Multi epoxy finishes.
- Material options include 9 distinct types (e.g., Baltic Birch Plywood).
- Price estimates vary significantly by process: CNC ($127-$187), Laser ($109-$160), and Multi-color Epoxy ($206-$303).
- Extracted cost breakdown components: Material, Epoxy, Machine time, and Labor.

## Concepts
- web scraping
- pricing logic
- dynamic DOM manipulation
- e-commerce product configuration

## Files
- `https://carltoncrafted.com/designs/?cat=Floral`

_Importance: 5 · Confidence: 1_

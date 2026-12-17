---
type: CommandRun
title: Extract API endpoints and vendor dependencies
description: Analyzing search application routes and third-party script integrations
resource: agentmemory://observation/obs_mudtgkq5_373ac5a5537c
tags: ["API endpoint discovery", "Third-party integrations", "Stripe API", "date-fns", "commandrun"]
timestamp: 2026-09-23T08:03:42.698233+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

The command parsed a local search script and a remote vendor script to identify internal application routes and external API dependencies. This helps map the application's surface area and third-party service integrations like Stripe.

## Facts
- Identified application routes: "/results" and "/search/advanced"
- Downloaded and analyzed vendor JS file: ps_vendor.js (152,241 bytes)
- Detected Stripe integration via https://js.stripe.com/v3/
- Detected date-fns library usage

## Concepts
- API endpoint discovery
- Third-party integrations
- Stripe API
- date-fns

## Files
- `/tmp/ps_search.js`
- `/tmp/ps_vendor.js`

_Importance: 5 · Confidence: 1_

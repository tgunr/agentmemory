---
type: CommandRun
title: Browser scrape of subq.ai for Savant and Snap pricing
description: post_tool_call hook output from browser_exec
resource: agentmemory://observation/obs_mxms7vfl_4723cb179086
tags: ["browser automation", "web scraping", "competitive intelligence", "product research", "commandrun"]
timestamp: 2026-12-14T04:37:59.649339+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 5
confidence: 1
---
# Summary

The agent ran JavaScript in a browser to scrape subq.ai looking for pricing and discount details for Savant and Snap products. The keyword search surfaced product announcements and version history but no actual pricing, discounts, or promotions, suggesting the information may require sales contact or a different page. This matters for competitive positioning and understanding SubQuadratic's public pricing strategy.

## Facts
- Tool: browser_exec, duration 4597ms, status ok, no error
- Navigated to https://subq.ai and extracted document.body.innerText
- Searched page text for keywords: snap, discount, promo, introductory, off
- Found references to SubQ Snap versions 1.1, 1.2, 1.3 and SubQ Savant
- No explicit pricing, discount, or promo information found on the page
- Workspace path: /Users/davec/.hermes/cache/browser-use/workspace/20261213_223328_ca00d5

## Concepts
- browser automation
- web scraping
- competitive intelligence
- product research

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20261213_223328_ca00d5`

_Importance: 5 · Confidence: 1_

---
type: Observation
title: SubQ pricing page load returned "Article not found"
description: browser_exec attempt to fetch https://subq.ai/pricing produced only company branding, no pricing details
resource: agentmemory://observation/obs_mxms5uxt_c3be4d79b5e4
tags: ["browser automation", "web scraping", "pricing page", "Subquadratic / SubQ", "browser-use", "observation"]
timestamp: 2026-12-14T04:36:25.697094+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 2
confidence: 1
---
# Summary

The agent tried to inspect Subquadratic's pricing page using browser automation, but the page served an "Article not found" error and only revealed company and product branding. As a result, no pricing information could be gathered from that URL and the attempt likely needs a different source or page path.

## Facts
- Tool browser_exec was called with code that opened https://subq.ai/pricing, waited for load, and printed document.body.innerText.slice(0,3000).
- Page body displayed "Article not found." instead of pricing content.
- Visible content was Subquadratic branding: navigation items Products, Research, About, Contact Sales, Try it now; products SubQ Savant and SubQ Snap; footer with © 2026 Subquadratic, Privacy · Terms · Usage Policy.
- No pricing figures, tiers, or plans were visible in the extracted text.
- The browser connection opened live.browser-use.com in the default browser per stderr note, with a workspace at /Users/davec/.hermes/cache/browser-use/workspace/20261213_223328_ca00d5.
- Task ID 20261213_223328_ca00d5, tool call call_03a564cf16c1d8f226ecc474, status ok, duration 9710 ms.

## Concepts
- browser automation
- web scraping
- pricing page
- Subquadratic / SubQ
- browser-use

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20261213_223328_ca00d5`

_Importance: 2 · Confidence: 1_

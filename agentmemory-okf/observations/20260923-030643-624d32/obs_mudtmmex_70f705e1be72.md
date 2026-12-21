---
type: Search
title: Search for "returned no CDP endpoint" located CDP error handling in browser_use_cli.py
description: Searched /Users/davec/.hermes/hermes-agent for CDP endpoint failure messages
resource: agentmemory://observation/obs_mudtmmex_70f705e1be72
tags: ["CDP endpoint", "browser automation", "Lightpanda", "cloud browser provider", "search"]
timestamp: 2026-09-23T08:08:24.823410+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

A file search for "returned no CDP endpoint" found three CDP failure error-handling sites in browser_use_cli.py covering Lightpanda, local Chromium, and cloud browser providers. Each site wraps backend startup failures in user-facing messages guiding users to switch backends or reinstall Chromium via `hermes tools`. This surfaces the CDP endpoint provisioning path used by Browser Use mode.

## Facts
- Search pattern: "returned no CDP endpoint"; path: /Users/davec/.hermes/hermes-agent; total_count: 33
- Matches found in /Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py
- Line 392: Lightpanda session error message references setting browser.engine to auto
- Line 417: local browser agent-browser error message references `hermes tools` → Browser Automation to reinstall Chromium
- Line 474: Cloud browser provider error message suggests switching to built-in browser tools
- Related context lines 387-396, 412-421, 469-479 show CDP URL retrieval and error export via _export_session_cdp

## Concepts
- CDP endpoint
- browser automation
- Lightpanda
- cloud browser provider

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py`

_Importance: 5 · Confidence: 1_

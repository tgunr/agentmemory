---
type: Error
title: Browser execution failed: no CDP endpoint available
description: Attempt to load reference page https://sapphire-quiet-vivid-giant.grok.me via browser_exec failed
resource: agentmemory://observation/obs_mtoaczb9_12aefae43f76
tags: ["browser automation", "CDP endpoint", "BrowserUseBrowserProvider", "cloud browser provider", "built-in browser tools", "error"]
timestamp: 2026-09-05T11:14:47.872820+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 2
confidence: 1
---
# Summary

An attempt to load and inspect a reference page's design through browser_exec was blocked because the cloud browser provider exposed no CDP endpoint. Browser automation in Browser Use mode is unavailable for this provider, and the built-in browser tools should be used instead.

## Facts
- browser_exec code attempted new_tab("https://sapphire-quiet-vivid-giant.grok.me"), then wait_for_load() and page_info() to inspect the page design
- Cloud browser provider BrowserUseBrowserProvider returned no CDP endpoint, so Browser Use mode cannot drive it
- The error advises switching to the built-in browser tools for this provider

## Concepts
- browser automation
- CDP endpoint
- BrowserUseBrowserProvider
- cloud browser provider
- built-in browser tools

_Importance: 2 · Confidence: 1_

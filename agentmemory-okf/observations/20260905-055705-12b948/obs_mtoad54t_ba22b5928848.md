---
type: Error
title: Browser execution failed: missing CDP endpoint
description: browser_exec on Cloud browser provider
resource: agentmemory://observation/obs_mtoad54t_ba22b5928848
tags: ["browser automation", "BrowserUseBrowserProvider", "CDP endpoint", "built-in browser tools", "error"]
timestamp: 2026-09-05T11:14:55.418766+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 2
confidence: 1
---
# Summary

The browser_exec call failed because the Cloud browser provider exposed no CDP endpoint. The error indicates Browser Use mode cannot drive this provider, so built-in browser tools should be used instead.

## Facts
- browser_exec attempted to run print("test").
- Cloud browser provider BrowserUseBrowserProvider returned no CDP endpoint.
- Browser Use mode cannot drive the provider; the built-in browser tools must be used instead.

## Concepts
- browser automation
- BrowserUseBrowserProvider
- CDP endpoint
- built-in browser tools

_Importance: 2 · Confidence: 1_

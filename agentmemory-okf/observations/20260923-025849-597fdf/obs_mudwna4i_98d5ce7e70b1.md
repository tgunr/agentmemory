---
type: Error
title: Smart Search page returns HTTP 404
description: Browser automation attempting to load TylerTech portal Smart Search
resource: agentmemory://observation/obs_mudwna4i_98d5ce7e70b1
tags: ["browser automation", "HTTP 404 error", "portal navigation", "Smart Search", "error"]
timestamp: 2026-09-23T09:32:54.371761+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Attempted to open the Smart Search page on the TylerTech portal using browser automation. The page returned an HTTP 404 error indicating the resource at /Portal/Home/SmartSearch cannot be found, possibly removed, renamed, or temporarily unavailable. This matters because it indicates the expected URL path is invalid or the feature is not deployed at this endpoint.

## Facts
- Navigated to https://portal-txpotter.tylertech.cloud/Portal/Home/SmartSearch via browser_exec
- Server returned HTTP 404: "The resource cannot be found" for /Portal/Home/SmartSearch
- Page title: "🐴 The resource cannot be found."
- Browser viewport: 1512x736
- Execution succeeded (exit_code 0) but the target resource does not exist

## Concepts
- browser automation
- HTTP 404 error
- portal navigation
- Smart Search

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_025849_597fdf`

_Importance: 5 · Confidence: 1_

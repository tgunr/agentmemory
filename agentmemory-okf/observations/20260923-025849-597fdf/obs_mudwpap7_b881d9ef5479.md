---
type: CommandRun
title: Browser link extraction on Tyler Odyssey Portal home
description: post_tool_call hook, browser_exec tool
resource: agentmemory://observation/obs_mudwpap7_b881d9ef5479
tags: ["browser automation", "link extraction", "portal navigation", "commandrun"]
timestamp: 2026-09-23T09:34:28.454496+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Executed browser automation JavaScript to load the portal home page and enumerate all links. The output reveals the Smart Search widget target URL (/Portal/Home/Dashboard/29) and related navigation endpoints, which are needed for subsequent portal interaction steps.

## Facts
- Navigated to https://portal-txpotter.tylertech.cloud/Portal/ and waited 3 seconds for load
- Extracted all anchor elements with href, id, and innerText via JavaScript
- Found Smart Search link at https://portal-txpotter.tylertech.cloud/Portal/Home/Dashboard/29
- Found Search Hearings link at https://portal-txpotter.tylertech.cloud/Portal/Home/Dashboard/26
- Found Sign In at /Portal/Account/Login and Register at /Portal/Account/Register
- Found external payment link to https://www.co.potter.tx.us/page/potter.Make.Payments

## Concepts
- browser automation
- link extraction
- portal navigation

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_025849_597fdf`

_Importance: 5 · Confidence: 1_

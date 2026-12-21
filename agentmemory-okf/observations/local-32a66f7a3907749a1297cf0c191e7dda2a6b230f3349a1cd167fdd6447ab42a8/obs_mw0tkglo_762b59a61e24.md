---
type: CommandRun
title: Craigslist RTX 3090 search via browser automation
description: browser_exec ran a search for RTX 3090 listings on chicago.craigslist.org
resource: agentmemory://observation/obs_mw0tkglo_762b59a61e24
tags: ["browser automation", "Craigslist search", "page_info extraction", "commandrun"]
timestamp: 2026-11-03T15:05:08.361383+00:00
source: agentmemory
session_id: local-32a66f7a3907749a1297cf0c191e7dda2a6b230f3349a1cd167fdd6447ab42a8
importance: 4
confidence: 1
---
# Summary

A browser automation script searched Craigslist Chicago for RTX 3090 graphics card listings sorted by date, waited for the page to load, and retrieved page metadata including URL, title, and dimensions. The search successfully redirected to Craigslist's main search interface with the query parameters preserved.

## Facts
- Tool used: browser_exec with post_tool_call hook
- Opened tab at https://chicago.craigslist.org/search/sss?query=rtx+3090&sort=date
- Redirected to https://www.craigslist.org/search/area/chicago?cat=sss&query=rtx%203090&sort=date#search=2~gallery~0
- Page title: "🐴 chicago for sale "rtx 3090" - craigslist"
- Viewport dimensions: 756x469
- Execution succeeded with exit code 0
- Workspace path: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_35b106a3bf6a4bc9bcb72142782784a2

## Concepts
- browser automation
- Craigslist search
- page_info extraction

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_35b106a3bf6a4bc9bcb72142782784a2`

_Importance: 4 · Confidence: 1_

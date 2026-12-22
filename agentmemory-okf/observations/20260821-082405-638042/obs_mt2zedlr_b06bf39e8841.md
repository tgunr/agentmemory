---
type: Error
title: browser_exec failed: unregistered browser plugin
description: Attempted to fetch Fireworks AI pricing page via curl
resource: agentmemory://observation/obs_mt2zedlr_b06bf39e8841
tags: ["browser plugin configuration", "hermes tools", "browser-use", "web scraping", "error"]
timestamp: 2026-08-21T13:24:47.581382+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 5
confidence: 1
---
# Summary

An attempt to scrape the Fireworks AI pricing page using curl through browser_exec failed because the browser backend is configured to use a 'browser-use' plugin that is not registered. The code never executed; the tool returned a configuration error before any network request was made.

## Facts
- Tool: browser_exec, hook: post_tool_call
- Code used hermes_tools.terminal to run curl against https://fireworks.ai/pricing
- Error: ValueError — browser configured to use 'browser-use' but no registered plugin with that name
- Suggested fix: run 'hermes tools' to change config key spelling or install the corresponding plugin

## Concepts
- browser plugin configuration
- hermes tools
- browser-use
- web scraping

## Files
- `https://fireworks.ai/pricing`

_Importance: 5 · Confidence: 1_

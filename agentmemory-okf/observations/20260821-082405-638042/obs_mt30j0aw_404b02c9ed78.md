---
type: Error
title: Browser plugin configuration mismatch in hermes tools
description: post_tool_call hook via browser_exec
resource: agentmemory://observation/obs_mt30j0aw_404b02c9ed78
tags: ["browser plugin configuration", "hermes tools", "browser-use", "web scraping with curl", "error"]
timestamp: 2026-08-21T13:56:23.236830+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 4
confidence: 1
---
# Summary

The browser_exec hook failed because hermes tools configuration references a 'browser-use' plugin that is not registered. The attempted code sought to scrape a Fireworks AI fire-pass page via curl after resolving a t.co redirect. No page content was retrieved due to the configuration mismatch.

## Facts
- Tool browser_exec attempted Python code using hermes_tools.terminal with curl commands
- Target URLs included t.co/8rSELKBaac and https://app.fireworks.ai/fire-pass
- Error: ValueError stating browser is configured to use 'browser-use' but no registered browser plugin has that name
- Suggested fix: run 'hermes tools' to change config key spelling or install corresponding plugin

## Concepts
- browser plugin configuration
- hermes tools
- browser-use
- web scraping with curl

## Files
- `https://app.fireworks.ai/fire-pass`

_Importance: 4 · Confidence: 1_

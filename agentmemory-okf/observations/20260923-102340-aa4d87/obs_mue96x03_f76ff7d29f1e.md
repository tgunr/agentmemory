---
type: Error
title: browser_exec failed to run python script
description: Attempted to fetch Medium article on CLAUDE.md best practices
resource: agentmemory://observation/obs_mue96x03_f76ff7d29f1e
tags: ["browser-harness failure", "CLAUDE.md best practices", "web scraping error", "error"]
timestamp: 2026-09-23T15:24:05.902966+00:00
source: agentmemory
session_id: 20260923_102340_aa4d87
importance: 4
confidence: 1
---
# Summary

The attempt to fetch external content regarding CLAUDE.md best practices failed because the browser-harness daemon could not initialize. This prevents the agent from retrieving the requested web content using the provided python snippet.

## Facts
- The python script intended to scrape a Medium article via requests.
- Execution failed with exit code 1.
- Error message indicates browser-harness daemon failed to start.
- Log path for debugging: /Users/davec/.config/browser-harness/tmp/bu-default.log

## Concepts
- browser-harness failure
- CLAUDE.md best practices
- web scraping error

## Files
- `/Users/davec/.config/browser-harness/tmp/bu-default.log`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Search for CDP endpoint error messages
description: Searching codebase for "returned no CDP endpoint" occurrences
resource: agentmemory://observation/obs_mudtt09q_8bdda201728d
tags: ["CDP endpoint", "browser engine configuration", "Lightpanda", "browser_use_cli", "commandrun"]
timestamp: 2026-09-23T08:13:22.714969+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 4
confidence: 1
---
# Summary

The user executed a grep command to find occurrences of a specific error message regarding CDP endpoints. The search identified several error handling paths in browser_use_cli.py related to browser engine failures.

## Facts
- Error message found in /Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py at lines 392, 417, and 474
- Errors relate to Lightpanda sessions, local browser startup, and cloud browser providers failing to return a CDP endpoint
- The error suggests setting browser.engine to auto to use local Chrome as a fallback

## Concepts
- CDP endpoint
- browser engine configuration
- Lightpanda
- browser_use_cli

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py`

_Importance: 4 · Confidence: 1_

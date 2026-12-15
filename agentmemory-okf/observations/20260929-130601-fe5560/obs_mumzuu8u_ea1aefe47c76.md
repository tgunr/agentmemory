---
type: Search
title: Search for prompt.submit in methods_prompt.py
description: Locating usage of prompt.submit pattern in the TUI gateway
resource: agentmemory://observation/obs_mumzuu8u_ea1aefe47c76
tags: ["prompt.submit", "session truncation", "stale truncation parameters", "logging warnings", "search"]
timestamp: 2026-09-29T18:12:41.500214+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

The user searched for occurrences of 'prompt.submit' within a specific python file to understand how submission prompts or errors are handled. The search revealed a logging event related to stale or unconfirmed truncation parameters during a submission process.

## Facts
- The string 'prompt.submit' was found in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Found at lines 259-262 inside a logger.warning call
- The warning indicates a refusal of unconfirmed truncation of a session when 'confirm_truncate' is missing from parameters
- There are 91 total matches for the pattern in the codebase

## Concepts
- prompt.submit
- session truncation
- stale truncation parameters
- logging warnings

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_

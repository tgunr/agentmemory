---
type: discovery
title: Locate prompt.submit method handler
description: Searching for registration of prompt.submit in tui_gateway
resource: agentmemory://observation/obs_mumzv5kh_f1eabd8813c2
tags: ["method registration", "session history truncation", "durable history", "tui_gateway", "discovery"]
timestamp: 2026-09-29T18:12:56.172435+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The user executed a grep command to find where the 'prompt.submit' method is implemented. The search identified the registration point and the main execution function within methods_prompt.py.

## Facts
- The `prompt.submit` method is registered via a decorator `@method("prompt.submit")` at line 564.
- The core logic is encapsulated in the `_run_prompt_submit` function called at line 520.
- The file contains significant logic regarding session history truncation, durability, and ordinality checks.

## Concepts
- method registration
- session history truncation
- durable history
- tui_gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
